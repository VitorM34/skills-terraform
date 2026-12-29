---
name: terraform-aws-eks
description: Como construir Amazon EKS com Terraform do jeito certo - cluster em 2+ AZs, acesso por access entries, endpoint da API público/privado, criptografia de secrets, managed node groups ou Auto Mode, add-ons e roles IAM, seguindo a documentação da AWS (EKS User Guide e Best Practices Guides) e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um cluster Kubernetes na AWS.
---

# EKS com Terraform

Fontes (lidas em 09/12/2026): EKS User Guide (`cluster-endpoint`, `managed-node-groups`, `access-entries`), EKS Best Practices Guides (`introduction`, `security`, `reliability`, `networking`, `karpenter`) e o provider (`r/eks_cluster`, `r/eks_node_group`, `r/eks_access_entry`, `r/eks_access_policy_association`, `r/eks_addon`). As páginas de segurança e confiabilidade do guia trazem só visão geral; as de cluster autoscaler, Auto Mode, escalabilidade e upgrades **não foram lidas**.

## 1. Decisões e regras da documentação

| Tema | Regra |
|---|---|
| Rede | subnets em **ao menos 2 AZs** com IPs livres; VPC CNI é o padrão; modo de prefixo para densidade de pods; IPv6 quando faltar IPv4 |
| Endpoint da API | padrão: público ligado, privado desligado. Se restringir CIDRs públicos, a AWS recomenda ligar o privado; privado exige `enable_dns_hostnames` e `enable_dns_support` no VPC |
| Acesso | **access entries** (forma recomendada); `authentication_mode = "API"` no exemplo da doc. Entradas do `aws-auth` não migram sozinhas |
| Nós | Auto Mode, Fargate, managed node groups ou autogerenciados. Em MNG, o cliente atualiza a AMI e **o MNG não escala sozinho** |
| Subnets privadas | precisam de NAT ou endpoints do ECR API, ECR DKR e gateway do S3 |
| Karpenter (se usado) | fixe a AMI em produção, rode o controller fora dos nós que ele gerencia, defina `limits` por NodePool, use `expireAfter` |

## 2. Recursos e ordem

1. Rede (`terraform-aws-vpc`) e roles IAM do cluster e dos nós (`terraform-aws-iam`)
2. `aws_eks_cluster` com `depends_on` do attachment da policy do cluster
3. `aws_eks_access_entry` + `aws_eks_access_policy_association`
4. `aws_eks_node_group` com `depends_on` das policies dos nós
5. `aws_eks_addon` (ex.: `vpc-cni`)

## 3. Código base: cluster com managed node group

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "private_subnet_ids" { type = list(string) }
variable "kubernetes_version" { type = string }
variable "admin_cidrs" { type = list(string) }
variable "admin_principal_arn" { type = string }

data "aws_iam_policy_document" "assume_cluster" {
  statement {
    actions = ["sts:AssumeRole", "sts:TagSession"]

    principals {
      type        = "Service"
      identifiers = ["eks.amazonaws.com"]
    }
  }
}

data "aws_iam_policy_document" "assume_node" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "cluster" {
  name               = "app-eks-cluster"
  assume_role_policy = data.aws_iam_policy_document.assume_cluster.json
}

resource "aws_iam_role_policy_attachment" "cluster" {
  role       = aws_iam_role.cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role" "node" {
  name               = "app-eks-node"
  assume_role_policy = data.aws_iam_policy_document.assume_node.json
}

resource "aws_iam_role_policy_attachment" "node" {
  for_each = toset([
    "AmazonEKSWorkerNodePolicy",
    "AmazonEKS_CNI_Policy",
    "AmazonEC2ContainerRegistryReadOnly",
  ])

  role       = aws_iam_role.node.name
  policy_arn = "arn:aws:iam::aws:policy/${each.key}"
}

resource "aws_kms_key" "eks" {
  description         = "Secrets do EKS"
  enable_key_rotation = true
}

resource "aws_eks_cluster" "main" {
  name                = "app"
  role_arn            = aws_iam_role.cluster.arn
  version             = var.kubernetes_version
  deletion_protection = true

  access_config {
    authentication_mode = "API"
  }

  vpc_config {
    subnet_ids              = var.private_subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = var.admin_cidrs
  }

  encryption_config {
    resources = ["secrets"]

    provider {
      key_arn = aws_kms_key.eks.arn
    }
  }

  depends_on = [aws_iam_role_policy_attachment.cluster]
}

resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "main"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = var.private_subnet_ids
  instance_types  = ["t3.medium"]

  scaling_config {
    desired_size = 2
    min_size     = 2
    max_size     = 4
  }

  update_config {
    max_unavailable = 1
  }

  depends_on = [aws_iam_role_policy_attachment.node]
}

resource "aws_eks_access_entry" "admin" {
  cluster_name  = aws_eks_cluster.main.name
  principal_arn = var.admin_principal_arn
}

resource "aws_eks_access_policy_association" "admin" {
  cluster_name  = aws_eks_cluster.main.name
  principal_arn = aws_eks_access_entry.admin.principal_arn
  policy_arn    = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"

  access_scope {
    type = "cluster"
  }
}

resource "aws_eks_addon" "vpc_cni" {
  cluster_name = aws_eks_cluster.main.name
  addon_name   = "vpc-cni"
}
```

Versão, tipo e tamanhos são do usuário. Downgrade de versão não é suportado.

## 4. Argumentos a decidir explicitamente

- `vpc_config`: `endpoint_private_access` (padrão false), `endpoint_public_access` (padrão true), `public_access_cidrs` (padrão `0.0.0.0/0`).
- `encryption_config { provider { key_arn = <KMS> } resources = ["secrets"] }`.
- `deletion_protection` (padrão false).
- Auto Mode: `compute_config.enabled`, `kubernetes_network_config.elastic_load_balancing.enabled` e `storage_config.block_storage.enabled` todos true, mais `bootstrap_self_managed_addons = false`.
- Node group: `instance_types` (padrão `["t3.medium"]`), `capacity_type` (`ON_DEMAND`/`SPOT`; Spot com tipos flexíveis e vários node groups), `node_repair_config.enabled` (padrão false). Apps com estado e EBS multi-AZ: um node group por AZ.

## 5. Armadilhas

- O access entry do role dos nós é criado pelo EKS; apagá-lo quebra a autenticação dos nós.
- Timeouts longos: cluster 30/60/15 min; node group 60 min.
- `bootstrap_self_managed_addons` e `kubernetes_network_config.service_ipv4_cidr` forçam recriação do cluster.

## 6. Checklist

- [ ] Subnets privadas em 2+ AZs, com NAT ou endpoints
- [ ] `authentication_mode = "API"` e access entries
- [ ] Endpoint: decidido com o usuário (público restrito por CIDR ou privado)
- [ ] Secrets criptografados com KMS
- [ ] `depends_on` das policies IAM no cluster e no node group
- [ ] Versão do Kubernetes decidida (sem downgrade)
