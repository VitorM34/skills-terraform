# Rede

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). Exemplos prontos: `devops-aws/references/terraform-examples.md`.

## aws_vpc
- Todos os argumentos são opcionais: `cidr_block` (ou IPAM com `ipv4_ipam_pool_id` + `ipv4_netmask_length`), `enable_dns_hostnames` (padrão false), `enable_dns_support` (padrão true), `instance_tenancy` (padrão `default`; `dedicated` tem taxa por região), `assign_generated_ipv6_cidr_block` (padrão false), `region`, `tags`.
- Atributos: `id`, `arn`, `default_security_group_id`, `main_route_table_id`, `default_route_table_id`, entre outros.

## aws_subnet
- Obrigatório: `vpc_id`. Opcionais: `cidr_block`, `availability_zone` ou `availability_zone_id`, `map_public_ip_on_launch` (padrão false), `assign_ipv6_address_on_creation` (false), `ipv6_cidr_block`, `private_dns_hostname_type_on_launch`.
- Timeouts: criar 10 m, apagar 20 m. Subnet associada a Lambda pode levar até 45 min para apagar.
- Para subnet num CIDR secundário, referencie o `vpc_id` de `aws_vpc_ipv4_cidr_block_association` para ordenar as dependências.

## aws_internet_gateway
- `vpc_id` opcional. A doc recomenda que a instância ou o EIP que usa o gateway declare `depends_on = [aws_internet_gateway.gw]`.

## aws_nat_gateway
- `availability_mode`: `zonal` (padrão) ou `regional`. `connectivity_type`: `public` (padrão) ou `private` (regional exige public).
- Zonal público: `allocation_id` e `subnet_id` obrigatórios. Regional: **não** informe `allocation_id` nem `subnet_id`; `vpc_id` obrigatório; `availability_zone_address` para modo manual (alterar entre automático e manual recria o gateway).
- Recomendado: `depends_on = [aws_internet_gateway.x]`.
- **Aviso**: não use `secondary_allocation_ids` junto com `aws_nat_gateway_eip_association` (diffs perpétuos). Timeouts: criar 10 m, apagar 30 m.

## aws_eip
- `domain = "vpc"`. Defina `instance` **ou** `network_interface`, nunca os dois. **Não use `network_interface` para associar EIP a `aws_lb` ou `aws_nat_gateway`** (use o `allocation_id` do recurso, ou dá `AuthFailure`).

## aws_route_table e aws_route_table_association
- `vpc_id` obrigatório; `route` com um destino (`cidr_block`, `ipv6_cidr_block` ou `destination_prefix_list_id`) e um alvo (`gateway_id`, `nat_gateway_id`, `vpc_peering_connection_id`, `transit_gateway_id`, `vpc_endpoint_id`, `egress_only_gateway_id` e outros). `route = []` remove as rotas gerenciadas.
- Não combine `route` inline com `aws_route`. A rota local do CIDR do VPC não pode ser especificada.
- Associação: `route_table_id` + `subnet_id` ou `gateway_id` (um dos dois). Se a subnet já está associada: `Resource.AlreadyAssociated`, a menos que importe a associação.

## aws_security_group
- `name` ou `name_prefix`; `description` (padrão "Managed by Terraform"; não pode ser vazio; força recriação); `vpc_id` (força recriação; sem ele usa o VPC padrão); `revoke_rules_on_delete` (padrão false).
- **Recomendação da doc**: evite `ingress`/`egress` inline; use os recursos de regra. Não misture os dois estilos. `ingress = []` e `egress = []` removem todas as regras (apenas omitir os argumentos não remove).
- A AWS cria uma saída liberada por padrão; o Terraform a remove na criação em VPC. Sem `cidr_blocks`, `ipv6_cidr_blocks`, etc., o tráfego é bloqueado.
- Timeouts: criar 10 m, apagar 15 m. A doc mostra `create_before_destroy` ao trocar o SG.

## aws_vpc_security_group_ingress_rule / egress_rule
- Obrigatórios: `security_group_id` e `ip_protocol` (`-1` = todos os protocolos, sem `from_port`/`to_port`). Um destes: `cidr_ipv4`, `cidr_ipv6`, `prefix_list_id`, `referenced_security_group_id`. `from_port` e `to_port` exigidos, exceto com `ip_protocol` `-1` ou `icmpv6`. Opcionais: `description`, `tags`.
- Atributos: `arn`, `security_group_rule_id`.
