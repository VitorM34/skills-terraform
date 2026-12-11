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

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_eks_cluster" "example" {
  name = "example"

  access_config {
    authentication_mode = "API"
  }

  role_arn = aws_iam_role.cluster.arn
  version  = "1.35"

  vpc_config {
    subnet_ids = [
      aws_subnet.az1.id,
      aws_subnet.az2.id,
      aws_subnet.az3.id,
    ]
  }

  # Ensure that IAM Role permissions are created before and deleted
  # after EKS Cluster handling. Otherwise, EKS will not be able to
  # properly delete EKS managed EC2 infrastructure such as Security Groups.
  depends_on = [
    aws_iam_role_policy_attachment.cluster_AmazonEKSClusterPolicy,
  ]
}

resource "aws_eks_node_group" "example" {
  cluster_name    = aws_eks_cluster.example.name
  node_group_name = "example"
  node_role_arn   = aws_iam_role.example.arn
  subnet_ids      = aws_subnet.example[*].id

  scaling_config {
    desired_size = 1
    max_size     = 2
    min_size     = 1
  }

  update_config {
    max_unavailable = 1
  }

  # Ensure that IAM Role permissions are created before and deleted after EKS Node Group handling.
  # Otherwise, EKS will not be able to properly delete EC2 Instances and Elastic Network Interfaces.
  depends_on = [
    aws_iam_role_policy_attachment.example-AmazonEKSWorkerNodePolicy,
    aws_iam_role_policy_attachment.example-AmazonEKS_CNI_Policy,
    aws_iam_role_policy_attachment.example-AmazonEC2ContainerRegistryReadOnly,
  ]
}

resource "aws_eks_access_policy_association" "example" {
  cluster_name  = aws_eks_cluster.example.name
  policy_arn    = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy"
  principal_arn = aws_iam_user.example.arn

  access_scope {
    type       = "namespace"
    namespaces = ["example-namespace"]
  }
}

resource "aws_eks_addon" "example" {
  cluster_name = aws_eks_cluster.example.name
  addon_name   = "vpc-cni"
}
```

`version = "1.35"` e os tamanhos são do exemplo; pergunte a versão ao usuário (sem `version`, o provider usa a mais recente; **downgrade não é suportado**).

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
