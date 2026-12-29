---
name: terraform-aws-security-groups
description: Como construir security groups na AWS com Terraform do jeito certo - um SG por papel (load balancer, aplicação, banco), regras com aws_vpc_security_group_ingress_rule e egress_rule, encadeamento por referência de SG, sem SSH aberto para a internet, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar security groups ou regras de firewall na AWS.
---

# Security groups com Terraform

Fontes (lidas em 09/12/2026): AWS VPC User Guide (`vpc-security-groups`, `security-group-rules`, `vpc-example-private-subnets-nat`, `amazon-vpc-limits`), ALB (`load-balancer-update-security-groups`), AWS Prescriptive Guidance Terraform (`structure.html`) e o provider (`r/security_group`, `r/vpc_security_group_ingress_rule`, `r/vpc_security_group_egress_rule`).

## Como o security group funciona

- **Stateful**: a resposta de um tráfego permitido sai sem regra de saída.
- **Só existe allow**, não existe deny. Vários SGs no mesmo recurso somam as regras.
- SG novo: nenhuma entrada; saída liberada por padrão (sem regras de saída, nada sai). O Terraform remove a saída padrão ao criar o SG em VPC.
- Pode usar outro SG como origem ou destino (mesmo VPC, ou VPCs com peering/transit gateway).
- Limites: 60 regras de entrada e 60 de saída por SG; 5 SGs por interface de rede.

## Regras da documentação

- **Boas práticas da AWS**: criar o mínimo de SGs; **não liberar `0.0.0.0/0` ou `::/0` em SSH (22) ou RDP (3389)**; não abrir faixas grandes de portas; considerar NACL como camada extra.
- **Provider**: use `aws_vpc_security_group_ingress_rule` e `aws_vpc_security_group_egress_rule`, **uma regra por recurso**. **Não misture** com `ingress`/`egress` inline nem com `aws_security_group_rule` (conflitos, diff perpétuo, regras sobrescritas).
- **Guia de Terraform da AWS**: restrinja a saída aos destinos necessários em vez de `0.0.0.0/0`.
- `description` do SG força recriação; `vpc_id` também (sem ele cai no VPC padrão).

## Padrão de encadeamento (página de exemplo do VPC e do ALB)

| SG | Entrada | Saída |
|---|---|---|
| `alb` | `0.0.0.0/0` na porta do listener (443/80); ICMP recomendado para Path MTU Discovery | para o SG `app` na porta da aplicação e do health check |
| `app` | **só do SG `alb`**, na porta da aplicação e do health check | o necessário (ex.: banco, endpoints) |
| `db` | **só do SG `app`**, na porta do banco | — |

Acesso administrativo: em vez de abrir SSH, use Session Manager (`terraform-aws-ec2`).

## Código base (exemplo da documentação do provider)

```hcl
resource "aws_security_group" "allow_tls" {
  name        = "allow_tls"
  description = "Allow TLS inbound traffic and all outbound traffic"
  vpc_id      = aws_vpc.main.id

  tags = {
    Name = "allow_tls"
  }
}

resource "aws_vpc_security_group_ingress_rule" "allow_tls_ipv4" {
  security_group_id = aws_security_group.allow_tls.id
  cidr_ipv4         = aws_vpc.main.cidr_block
  from_port         = 443
  ip_protocol       = "tcp"
  to_port           = 443
}

resource "aws_vpc_security_group_egress_rule" "allow_all_traffic_ipv4" {
  security_group_id = aws_security_group.allow_tls.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1" # semantically equivalent to all ports
}
```

Para encadear, troque `cidr_ipv4` por `referenced_security_group_id = aws_security_group.alb.id`. Cada regra precisa de exatamente uma origem/destino entre `cidr_ipv4`, `cidr_ipv6`, `prefix_list_id` e `referenced_security_group_id`; `ip_protocol = "-1"` dispensa `from_port`/`to_port`.

## Armadilhas

- Trocar um SG em uso: a doc do provider mostra `lifecycle { create_before_destroy = true }` (e `name_prefix`, porque o nome precisa ser único).
- `ingress = []` remove todas as regras inline; só apagar o bloco não remove.
- NAT gateway não aceita SG (use NACL).

## Checklist

- [ ] Um SG por papel, sem regras inline
- [ ] Nenhum 22/3389 aberto para `0.0.0.0/0`
- [ ] App aceita só do SG do ALB; banco só do SG do app
- [ ] Saída restrita ao necessário quando possível

## SG padrão, listas de prefixos e outras VPCs

Fontes (lidas em 28/12/2026): https://docs.aws.amazon.com/vpc/latest/userguide/default-security-group.html , provider `r/default_security_group`, `r/ec2_managed_prefix_list`, `r/vpc_security_group_vpc_association`.

- **SG padrão**: recurso criado sem SG cai nele, e ele não pode ser apagado. `aws_default_security_group` adota o SG e **remove todas as regras** no primeiro apply: confira antes se algo o usa.
- **Prefix list**: uma lista de CIDRs (escritório, VPN) usada em várias regras. O `max_entries` conta na cota de regras do SG. Não misture `entry` inline com `aws_ec2_managed_prefix_list_entry`.
- **Outras VPCs**: `aws_vpc_security_group_vpc_association` (mesma região). O SG padrão não pode ser compartilhado.

```hcl
variable "vpc_id" { type = string }
variable "office_cidr" { type = string }
variable "app_security_group_id" { type = string }

resource "aws_default_security_group" "locked" {
  vpc_id = var.vpc_id
}

resource "aws_ec2_managed_prefix_list" "office" {
  name           = "office"
  address_family = "IPv4"
  max_entries    = 5

  entry {
    cidr = var.office_cidr
  }
}

resource "aws_vpc_security_group_ingress_rule" "office" {
  security_group_id = var.app_security_group_id
  prefix_list_id    = aws_ec2_managed_prefix_list.office.id
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
}
```

## O que o SG não filtra

DNS, DHCP, metadados da instância e da tarefa ECS, ativação do Windows, Amazon Time Sync e os IPs reservados do roteador da VPC. Para proteger os metadados, use `metadata_options` (ver `terraform-aws-ec2`). Não abra faixas grandes de portas.
