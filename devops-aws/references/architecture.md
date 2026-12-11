# Arquitetura básica que escala na AWS

Fonte: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html e as páginas citadas nas outras referências (lidas em 09/12/2026).

## Layout descrito pela AWS

A página descreve um layout resiliente de produção: servidores em **duas AZs** (Auto Scaling group + Application Load Balancer) em **subnets privadas**, saindo para a internet por **NAT**.

- Subnets públicas: cada uma com um NAT gateway e um nó do load balancer. Subnets privadas nas duas AZs.
- Tabela de rotas pública: `local` e `0.0.0.0/0` → internet gateway. Privada: `local` e `0.0.0.0/0` → NAT gateway. Extras opcionais: `::/0` → egress-only internet gateway, rota de gateway endpoint do S3.
- No console, a opção "VPC and more" usa 2 AZs, 2 subnets públicas e 2 privadas e **"NAT gateways: 1 per AZ"** para resiliência.
- Security group dos servidores: libera a porta do listener e a do health check **só a partir do security group do load balancer**.
- Para apagar: delete os NAT gateways antes do VPC.

## Princípios da AWS que sustentam o desenho

- Well-Architected, pilar de Reliability: áreas de fundação (cotas de serviço, topologia de rede), arquitetura de workload, gestão de mudança (monitorar, **adaptar à demanda**), gestão de falhas (backup, isolamento de falha, resistir a falha de componente). Fonte: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html (as subpáginas rel01–rel13 não foram lidas).
- Well-Architected, pilar de Security: camadas de controle e automação; proteção de rede, de compute e de dados em repouso e em trânsito. Fonte: .../security-pillar/welcome.html (subpáginas sec01–sec11 não lidas).
- A própria página do framework recomenda **infraestrutura como código e guardrails automatizados**.

## Ordem de montagem (dependências)

1. `aws_vpc` → `aws_subnet` (por AZ, públicas e privadas) → `aws_internet_gateway`
2. `aws_eip` + `aws_nat_gateway` (um por AZ, em subnet pública, `depends_on` do internet gateway) → `aws_route_table` e `aws_route_table_association`
3. `aws_security_group` (ALB, app, banco) com `aws_vpc_security_group_ingress_rule` / `egress_rule`
4. `aws_iam_role` + `aws_iam_instance_profile` das instâncias; `aws_launch_template`
5. `aws_lb`, `aws_lb_target_group`, `aws_lb_listener` (HTTPS com `aws_acm_certificate` e `aws_acm_certificate_validation`)
6. `aws_autoscaling_group` (com `target_group_arns` ou `traffic_source`) e `aws_autoscaling_policy`
7. `aws_db_subnet_group` → `aws_db_instance`
8. `aws_s3_bucket` + `aws_s3_bucket_public_access_block` + versionamento + criptografia
9. `aws_route53_zone`/`aws_route53_record`
10. `aws_sns_topic` + `aws_cloudwatch_metric_alarm`
