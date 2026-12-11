# Rede e segurança: VPC, subnets, NAT, security groups

Fontes (docs.aws.amazon.com/vpc/latest/userguide/, lidas em 09/12/2026): `vpc-cidr-blocks`, `subnet-sizing`, `configure-subnets`, `vpc-nat-gateway`, `nat-gateway-basics`, `nat-gateways-regional`, `nat-gateway-scenarios`, `nat-gateway-pricing`, `vpc-security-groups`, `security-group-rules`, `vpc-network-acls`, `vpc-security-best-practices`, `amazon-vpc-limits`.

## VPC e CIDR

- CIDR IPv4 do VPC entre **/16 e /28**. Use faixas RFC 1918 (10/8, 172.16/12, 192.168/16). Não pode: 0.0.0.0/8, 127.0.0.0/8, 169.254.0.0/16, 224.0.0.0/4. **Evite 172.17.0.0/16** (usado por alguns serviços).
- O CIDR existente não pode ser redimensionado (dá para associar CIDRs secundários); com peering ativo, CIDRs não podem se sobrepor.
- Não há cobrança pelo VPC em si; há por componentes como NAT gateway. Cotas (por região): 5 VPCs, 200 subnets por VPC, 5 internet gateways, 5 NAT gateways por AZ.

## Subnets

- Cada subnet fica inteira em **uma AZ**. Espalhe em várias AZs para tolerar falha de uma delas.
- Subnet **pública** tem rota direta para um internet gateway; **privada** não, e precisa de NAT para sair. A AWS recomenda subnets privadas (e bastion ou NAT para acesso à internet).
- Tamanho de subnet /28 a /16; os 4 primeiros e o último IP de cada subnet não são utilizáveis (no 10.0.0.0/24: .0, .1, .2, .3 e .255).
- Toda subnet tem uma tabela de rotas e uma network ACL (por padrão, a principal e a padrão).
- Provider: `aws_vpc` (`enable_dns_hostnames` e `enable_dns_support`; RDS público exige ambos ligados), `aws_subnet` (`map_public_ip_on_launch` padrão false), `aws_internet_gateway`. A doc do provider manda o recurso que usa o internet gateway declarar `depends_on` dele.

## NAT Gateway

- Permite saída de recursos privados, mas **não aceita conexões iniciadas de fora**; a AWS recomenda NAT gateway em vez de NAT instance.
- **Zonal**: criado em uma AZ, redundante dentro dela, precisa de subnet pública e Elastic IP. Se várias AZs usam um só e essa AZ cai, as outras perdem saída: **crie um por AZ e roteie cada AZ para o seu**.
- **Regional**: expande entre AZs conforme a carga (pode levar até 60 min depois de um recurso subir numa AZ nova), não precisa de subnet pública nem de edição de rotas; a AWS orienta usar regional na maioria dos casos e zonal para conectividade privada. Provider: `aws_nat_gateway` com `availability_mode = "regional"` (não aceita `allocation_id` nem `subnet_id`; exige `vpc_id`).
- Não aceita security group (use NACL). Largura de banda de 5 Gbps escalando até 100 Gbps.
- **Custo**: cobra por hora disponível e por GB processado. Para reduzir: recursos na mesma AZ do gateway, e endpoints de gateway/interface para serviços da AWS.
- Provider: não combine `aws_nat_gateway` com `secondary_allocation_ids` e `aws_nat_gateway_eip_association`.

## Security groups

- **Stateful**; só regras de **allow** (não existe deny). SG novo: sem entrada, saída liberada por padrão (sem regras de saída, nada sai). Vários SGs no mesmo recurso se somam.
- Pode referenciar outro SG como origem/destino (mesmo VPC, ou VPCs com peering/transit gateway), o que aplica aos IPs privados das instâncias do SG referenciado.
- **Boas práticas da página**: criar o mínimo de SGs; **não permitir `0.0.0.0/0` ou `::/0` em SSH (22) ou RDP (3389)**; não abrir faixas grandes de portas; considerar NACL com regras parecidas como camada extra.
- Limites: 60 regras de entrada e 60 de saída por SG (padrão); 5 SGs por interface de rede.
- **NACL**: stateless, no nível da subnet, regras numeradas de 1 a 32766 (menor número primeiro), a padrão libera tudo.
- Provider: use `aws_vpc_security_group_ingress_rule` e `aws_vpc_security_group_egress_rule` (uma regra por recurso) em vez de `ingress`/`egress` inline. **Não misture inline com os recursos de regra** nem com `aws_security_group_rule` (conflito, diffs perpétuos, regras sobrescritas). O guia da AWS também manda restringir a saída a destinos necessários em vez de `0.0.0.0/0`.
- Encadeamento recomendado (página de exemplo): servidores só aceitam a porta do listener e a do health check a partir do SG do load balancer; o SG do ALB aceita `0.0.0.0/0` na porta do listener e sai só para o SG das instâncias.

## Rotas

- `aws_route_table` com `route` inline **não pode** ser combinado com recursos `aws_route`. A API aceita NAT ID em `gateway_id`, causando diff permanente: use `nat_gateway_id`. Uma subnet já associada a outra tabela dá `Resource.AlreadyAssociated`.

## Outras recomendações da página de boas práticas do VPC

Flow Logs para monitorar tráfego, Network Access Analyzer, AWS Network Firewall, GuardDuty, IAM (federação, usuários e roles). A página diz que são orientações gerais, não uma solução completa de segurança.
