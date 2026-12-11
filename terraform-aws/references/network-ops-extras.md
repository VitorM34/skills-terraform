# Endpoints, Flow Logs, NACL, EBS, SSM, RDS Proxy, Aurora e escala agendada

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026).

## aws_vpc_endpoint
- `vpc_id` obrigatório e exatamente um entre `service_name`, `resource_configuration_arn`, `service_network_arn`. `vpc_endpoint_type`: `Gateway` (padrão), `Interface`, `GatewayLoadBalancer`, `Resource`, `ServiceNetwork`, `Tunnel`. Gateway: `route_table_ids`. Interface: `subnet_ids`, `security_group_ids` (SG padrão se omitido), `private_dns_enabled` (padrão false). `policy` padrão: acesso total.
- Aviso: não use o mesmo ID em `aws_vpc_endpoint` e em recursos de associação (rota, SG, subnet): sobrescreve a associação.

```hcl
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.us-west-2.s3"
}
```

## aws_flow_log
Um entre `vpc_id`, `subnet_id`, `eni_id` (e outros) e `traffic_type` (`ACCEPT`, `REJECT`, `ALL`). `log_destination_type` padrão `cloud-watch-logs` (ou `s3`, `kinesis-data-firehose`). `max_aggregation_interval` 60 ou 600 (padrão 600).

```hcl
resource "aws_flow_log" "example" {
  log_destination      = aws_s3_bucket.example.arn
  log_destination_type = "s3"
  traffic_type         = "ALL"
  vpc_id               = aws_vpc.example.id
}
```

## aws_network_acl e aws_network_acl_rule
- `aws_network_acl`: `vpc_id`; regras `ingress`/`egress` com `action`, `from_port`, `to_port`, `protocol`, `rule_no` obrigatórios. **Não misture regras inline com `aws_network_acl_rule`** (sobrescreve); não use o mesmo subnet ID em um NACL e numa associação.
- `aws_network_acl_rule`: `network_acl_id`, `protocol`, `rule_number`, `rule_action` (`allow` ou `deny`); `egress` padrão false; `cidr_block` ou `ipv6_cidr_block`.

## EBS
- `aws_ebs_volume`: `availability_zone` obrigatório e ao menos um entre `size` e `snapshot_id`. **`type` padrão `gp2`** (aceita `standard`, `gp2`, `gp3`, `io1`, `io2`, `sc1`, `st1`; a AWS descreve gp3 como o de uso geral mais novo). `iops` só para io1, io2, gp3; `throughput` só gp3; `kms_key_id` exige `encrypted = true`; `final_snapshot` padrão false.
- `aws_volume_attachment`: `device_name`, `instance_id`, `volume_id`; `force_detach` arrisca perda de dados. Não misture com `ebs_block_device` do mesmo `aws_instance`.

## SSM Parameter Store
`aws_ssm_parameter`: `name`, `type` (`String`, `StringList`, `SecureString`) e exatamente um entre `value`, `value_wo` (write-only, Terraform 1.11+, exige `value_wo_version`) e `insecure_value`. **Valores `SecureString` ficam em texto puro no state**; `insecure_value` nunca é marcado como sensível.

## RDS Proxy
- `aws_db_proxy`: `name`, `engine_family` (`MYSQL`, `POSTGRESQL`, `SQLSERVER`), `role_arn`, `vpc_subnet_ids`; `auth { auth_scheme = "SECRETS", iam_auth }`; `require_tls`; `idle_client_timeout`. Timeouts: 30/30/60 m.
- `aws_db_proxy_default_target_group`: `db_proxy_name`, `connection_pool_config { max_connections_percent, max_idle_connections_percent, connection_borrow_timeout, init_query, session_pinning_filters }`. O Terraform não cria nem destrói: importa na criação.
- `aws_db_proxy_target`: `db_proxy_name`, `target_group_name` e `db_instance_identifier` **ou** `db_cluster_identifier`. Nos dois, a doc manda `replace_triggered_by` apontando para o `id` de `aws_db_proxy`.

## Aurora
- `aws_rds_cluster`: `engine` (`aurora-mysql`, `aurora-postgresql`, `mysql`, `postgres`). Padrões: `engine_mode` `provisioned`; `backup_retention_period` **1**; `storage_encrypted` false (provisioned); `deletion_protection` false; `skip_final_snapshot` false; `apply_immediately` false; `auto_minor_version_upgrade` true. Senha: `master_password` ou `manage_master_user_password` (não combinar) ou `master_password_wo`; **usuário e senha ficam em texto puro no state**.
- `serverlessv2_scaling_configuration { min_capacity, max_capacity }`: a página do provider diz 0 a 256 em passos de 0,5; a página da AWS diz até 384 ACU. Instâncias usam `instance_class = "db.serverless"`.
- `availability_zones` (máx. 3; o RDS atribui 3 se menos; **não preencha por data source**). Multi-AZ DB cluster só MySQL e PostgreSQL. Timeouts: 120 m.
- `aws_rds_cluster_instance`: `cluster_identifier`, `instance_class`, `engine`; `promotion_tier` padrão 0 (menor número = maior prioridade). Deletion protection é só do cluster; para proteger instância, use `prevent_destroy`. A versão do engine se atualiza no `aws_rds_cluster`, não aqui.

## Escala agendada
`aws_autoscaling_schedule`: `autoscaling_group_name`, `scheduled_action_name`; `min_size`, `max_size`, `desired_capacity` com padrão 0 (use -1 para não alterar); `recurrence` (cron) e `time_zone` (IANA); `start_time`/`end_time` em UTC (`YYYY-MM-DDThh:mm:ssZ`).
