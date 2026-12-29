---
name: terraform-aws-vpc
description: Como construir a rede na AWS com Terraform do jeito certo - VPC, subnets públicas e privadas em várias AZs, internet gateway, NAT gateway (zonal ou regional), tabelas de rota, VPC endpoints, network ACL e Flow Logs, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar, alterar ou revisar a rede (VPC, subnet, NAT, rota, endpoint) de uma infraestrutura AWS.
---

# VPC com Terraform

Fontes (lidas em 09/12/2026): AWS VPC User Guide (`vpc-cidr-blocks`, `subnet-sizing`, `configure-subnets`, `vpc-example-private-subnets-nat`, `nat-gateway-basics`, `nat-gateways-regional`, `nat-gateway-pricing`, `vpc-network-acls`, `flow-logs`, `amazon-vpc-limits`, `vpc-security-best-practices`), AWS PrivateLink (`vpc-endpoints-s3`) e o provider (`r/vpc`, `r/subnet`, `r/internet_gateway`, `r/nat_gateway`, `r/eip`, `r/route_table`, `r/route_table_association`, `r/vpc_endpoint`, `r/flow_log`, `r/network_acl`). Security groups: `terraform-aws-security-groups`. Regras gerais de Terraform: `terraform-project-structure`, `terraform-modules`.

## 1. Planeje antes de escrever

| Decisão | Regra da documentação |
|---|---|
| CIDR do VPC | entre /16 e /28; faixas RFC 1918 (10/8, 172.16/12, 192.168/16); **evite 172.17.0.0/16**; não dá para redimensionar depois (só adicionar CIDR secundário); sem sobreposição com redes que vão fazer peering |
| Subnets | cada subnet fica em **uma AZ**; espalhe em várias AZs; /16 a /28; os 4 primeiros e o último IP não são usáveis |
| Pública × privada | pública tem rota para internet gateway; privada não. A AWS **recomenda privadas** para servidores |
| Saída da subnet privada | NAT gateway (a AWS recomenda NAT gateway em vez de NAT instance) |
| Cotas | 5 VPCs por região, 200 subnets por VPC, 5 NAT gateways por AZ |

Layout de referência da AWS (página de exemplo com NAT): **2 AZs, 2 subnets públicas e 2 privadas, 1 NAT gateway por AZ**, load balancer nas públicas e servidores nas privadas.

## 2. Recursos e ordem

1. `aws_vpc` (`cidr_block`; `enable_dns_support` padrão true; `enable_dns_hostnames` padrão **false**: ligue se for usar RDS público, EKS privado ou hostnames)
2. `aws_subnet` por AZ e por tipo (`map_public_ip_on_launch` padrão false; use `availability_zone`)
3. `aws_internet_gateway`
4. `aws_eip` (`domain = "vpc"`) + `aws_nat_gateway` em cada subnet pública, com `depends_on = [aws_internet_gateway.x]`
5. `aws_route_table` pública (`0.0.0.0/0` → internet gateway) e privada por AZ (`0.0.0.0/0` → NAT da mesma AZ, usando `nat_gateway_id`)
6. `aws_route_table_association` para cada subnet
7. Opcionais: `aws_vpc_endpoint` (S3 gateway), `aws_flow_log`, `aws_network_acl`

## 3. Código base: VPC completa em 2 AZs

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "region" { type = string }

variable "azs" {
  type = map(object({
    public_cidr  = string
    private_cidr = string
  }))
  description = "Uma entrada por AZ, com a chave sendo o nome da AZ"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
}

resource "aws_subnet" "public" {
  for_each = var.azs

  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.value.public_cidr
}

resource "aws_subnet" "private" {
  for_each = var.azs

  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.value.private_cidr
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

resource "aws_eip" "nat" {
  for_each = var.azs

  domain     = "vpc"
  depends_on = [aws_internet_gateway.main]
}

resource "aws_nat_gateway" "main" {
  for_each = var.azs

  allocation_id = aws_eip.nat[each.key].id
  subnet_id     = aws_subnet.public[each.key].id
  depends_on    = [aws_internet_gateway.main]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}

resource "aws_route_table" "private" {
  for_each = var.azs

  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[each.key].id
  }
}

resource "aws_route_table_association" "public" {
  for_each = var.azs

  subnet_id      = aws_subnet.public[each.key].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  for_each = var.azs

  subnet_id      = aws_subnet.private[each.key].id
  route_table_id = aws_route_table.private[each.key].id
}

resource "aws_vpc_endpoint" "s3" {
  vpc_id          = aws_vpc.main.id
  service_name    = "com.amazonaws.${var.region}.s3"
  route_table_ids = [for rt in aws_route_table.private : rt.id]
}
```

CIDRs são de exemplo. Para Flow Logs, adicione `aws_flow_log` com `vpc_id`, `traffic_type` e o destino.

## 4. NAT: zonal ou regional

- **Zonal** (padrão): fica numa AZ e precisa de subnet pública e Elastic IP. Se várias AZs usam um só e a AZ cai, as outras perdem a saída: **um por AZ**.
- **Regional**: `availability_mode = "regional"` + `vpc_id`, **sem** `allocation_id` nem `subnet_id`; expande entre AZs (até 60 min numa AZ nova); a AWS orienta usar regional na maioria dos casos e zonal para conectividade privada.
- **Custo**: cobra por hora e por GB processado. Para reduzir: recursos na mesma AZ do NAT e **VPC endpoints** para serviços da AWS (endpoint de gateway do S3 e do DynamoDB não tem custo adicional).

## 5. Armadilhas que a documentação aponta

- `aws_route_table`: `route` inline **não combina** com `aws_route`; NAT ID em `gateway_id` gera diff permanente (use `nat_gateway_id`); subnet já associada dá `Resource.AlreadyAssociated`.
- `aws_nat_gateway`: não use `secondary_allocation_ids` junto com `aws_nat_gateway_eip_association`.
- `aws_eip`: não associe EIP a LB ou NAT por `network_interface` (use o `allocation_id` do recurso).
- `aws_vpc_endpoint`: não repita o mesmo ID em recursos de associação.
- `aws_network_acl`: não misture regras inline com `aws_network_acl_rule`. NACL é stateless (o retorno precisa de regra); a padrão libera tudo.
- Flow Logs: configuração não muda depois de criada (recrie); não registram DNS da Amazon, metadados, DHCP, ARP.
- Apagando: delete os NAT gateways antes do VPC.

## 6. Checklist

- [ ] CIDR RFC 1918, sem sobreposição, com espaço para crescer
- [ ] Subnets públicas e privadas em 2+ AZs
- [ ] NAT por AZ (ou regional) e rota privada para o NAT da mesma AZ
- [ ] Endpoint de gateway do S3 se houver tráfego para S3
- [ ] Flow Logs se o usuário quiser auditoria de tráfego (há cobrança)
- [ ] Recursos com `tags` (padrão `default_tags` no provider; ver `terraform-aws`)
- [ ] `terraform fmt -check`, `terraform validate`, `terraform plan`; **sem `apply` sem pedido**
