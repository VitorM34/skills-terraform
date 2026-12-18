---
name: terraform-aws-ec2
description: Como construir instâncias EC2 com Terraform do jeito certo - aws_instance ou launch template, AMI por data source, subnet privada, security group, IAM instance profile, acesso por Session Manager em vez de SSH, metadados, discos EBS criptografados e user_data, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar uma instância EC2, volume EBS ou launch template.
---

# EC2 com Terraform

Fontes (lidas em 09/12/2026): provider (`r/instance`, `r/launch_template`, `r/ebs_volume`, `r/volume_attachment`, `r/iam_instance_profile`, `r/iam_role`), AWS Systems Manager (`session-manager`, `session-manager-prerequisites`, `session-manager-getting-started-instance-profile`, `setup-create-vpc`), EBS (`ebs-volume-types`, `ebs-encryption`, `ebs-snapshots`), CloudWatch (`cloudwatch_concepts`). Para várias instâncias que escalam, use `terraform-aws-autoscaling` (launch template + ASG) em vez de `aws_instance` solta.

## 1. Decida

| Pergunta | Caminho |
|---|---|
| Uma máquina fixa? | `aws_instance` |
| Várias, com escala ou substituição automática? | `aws_launch_template` + `terraform-aws-autoscaling` |
| Onde fica? | subnet **privada** (a AWS recomenda), atrás de load balancer se receber tráfego (`terraform-aws-alb`) |
| Como o admin entra? | **Session Manager**: sem portas de entrada, sem bastion, sem chave SSH (benefícios citados pela AWS) |

## 2. Recursos e ordem

1. `aws_security_group` da instância (`terraform-aws-security-groups`)
2. `aws_iam_role` (trust em `ec2.amazonaws.com`) + `aws_iam_role_policy_attachment` com **`AmazonSSMManagedInstanceCore`** (para Session Manager) + `aws_iam_instance_profile`
3. `data "aws_ami"` (ou parâmetro SSM em `ami`)
4. `aws_instance` (ou `aws_launch_template`)
5. Volumes extras: `aws_ebs_volume` + `aws_volume_attachment`

## 3. Código base (exemplos da documentação do provider)

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "example" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "HelloWorld"
  }
}

resource "aws_iam_instance_profile" "test_profile" {
  name = "test_profile"
  role = aws_iam_role.role.name
}

data "aws_iam_policy_document" "assume_role" {
  statement {
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }

    actions = ["sts:AssumeRole"]
  }
}

resource "aws_iam_role" "role" {
  name               = "test_role"
  path               = "/"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json
}
```

A doc também mostra `ami = "resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"`. AMI, tipo e nomes são do exemplo. Para o Session Manager, anexe ao role a policy gerenciada `arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore` com `aws_iam_role_policy_attachment`.

Argumentos que a instância de produção deve declarar (todos existem no provider): `subnet_id` (privada), `vpc_security_group_ids`, `iam_instance_profile`, `root_block_device { encrypted = true }` (padrão é **false**), `metadata_options`, `monitoring` (existe no provider; a AWS pede monitoramento detalhado para métricas de 1 minuto, mas a página `r/instance` lida não explica o efeito do argumento: confirme), `user_data`.

## 4. Session Manager (acesso sem SSH)

- SSM Agent 2.3.68.0+ (3.0.222.0+ para port forwarding e SSH); saída HTTPS 443 para `ssm`, `ssmmessages` e `ec2messages`, pelo NAT ou por **endpoints de interface** (`aws_vpc_endpoint` com `vpc_endpoint_type = "Interface"` e SG liberando 443 da subnet privada).
- O recomendado pela AWS é a configuração de gerenciamento de host padrão da conta; a alternativa é o instance profile com `AmazonSSMManagedInstanceCore`.
- Logging de sessão em S3 ou CloudWatch Logs; **não existe logging para port forwarding e SSH**.

## 5. Discos (EBS)

- `aws_ebs_volume`: `type` padrão do provider é **`gp2`**; na tabela da AWS, gp3 vai de 1 GiB a 64 TiB, até 80.000 IOPS e 2.000 MiB/s; gp2 vai até 16 TiB, 16.000 IOPS e 250 MiB/s. Declare `type`, `encrypted = true` e, se quiser, `kms_key_id`.
- Criptografia não pode ser removida depois; volume existente não é criptografado direto (snapshot + cópia). Com "criptografia por padrão" ligada na conta, novos volumes usam a chave padrão.
- A AWS **não faz backup do EBS por você**: use snapshots ou AWS Backup (`terraform-aws-governance`).
- Não misture `ebs_block_device` do `aws_instance` com `aws_ebs_volume` + `aws_volume_attachment` na mesma instância; mudanças em `ebs_block_device` de instância existente não são detectadas.

## 6. Armadilhas do provider

- `network_interface` está **deprecado** (use `primary_network_interface`). Em VPC use `vpc_security_group_ids`, não `security_groups`.
- Mudar `instance_type` faz stop/start; `user_data` também faz stop/start, a menos que `user_data_replace_on_change = true` (aí recria).
- `metadata_options.http_tokens` tem padrão `optional`; o exemplo de launch template da doc usa `http_tokens = "required"`.
- Não use `volume_tags` se as tags de volume são gerenciadas em outro recurso.
- Alarmes de EC2 com monitoramento básico precisam de período ≥ 300 s (CloudWatch).

## 7. Checklist

- [ ] Subnet privada + SG próprio sem SSH aberto
- [ ] Instance profile com `AmazonSSMManagedInstanceCore` (acesso por Session Manager)
- [ ] Disco raiz e volumes com `encrypted = true`
- [ ] AMI por data source ou parâmetro SSM, como nos exemplos da doc
- [ ] Monitoramento detalhado se houver alarmes ou escala por minuto (a AWS pede isso; confirme na página `r/instance` qual argumento o liga)
- [ ] Mais de uma instância? Use launch template + ASG
