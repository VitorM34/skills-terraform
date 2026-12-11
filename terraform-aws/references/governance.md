# Governança: CloudTrail, Config, GuardDuty, Backup, Organizations, Security Hub

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). Organizations e Security Hub só em resumo.

## aws_cloudtrail
- Obrigatórios: `name`, `s3_bucket_name`. Trail multi-região deve ser criado na região de origem; trail de organização, na conta de gerenciamento.
- Padrões: `enable_logging` true; `include_global_service_events` true; `is_multi_region_trail` false; `is_organization_trail` false; `enable_log_file_validation` **false** (ligue explicitamente); `recursive_logging` true.
- `event_selector` e `advanced_event_selector` **conflitam**; `data_resource.type`: `AWS::S3::Object`, `AWS::Lambda::Function`, `AWS::DynamoDB::Table`. `cloud_watch_logs_group_arn` exige o sufixo `:*`. Use `depends_on` da política do bucket.

```hcl
resource "aws_cloudtrail" "example" {
  depends_on = [aws_s3_bucket_policy.example]

  name                          = "example"
  s3_bucket_name                = aws_s3_bucket.example.id
  s3_key_prefix                 = "prefix"
  include_global_service_events = false
}
```

## AWS Config
- `aws_config_configuration_recorder`: `role_arn` obrigatório; `name` padrão `default`. **O recurso não inicia o recorder** (precisa do delivery channel e de `aws_config_configuration_recorder_status`). `recording_group.all_supported` padrão true.
- `aws_config_config_rule`: `name` e `source { owner = "AWS" | "CUSTOM_LAMBDA" | "CUSTOM_POLICY", source_identifier }`. Exige um recorder existente; use `depends_on`.

```hcl
resource "aws_config_config_rule" "r" {
  name = "example"

  source {
    owner             = "AWS"
    source_identifier = "S3_BUCKET_VERSIONING_ENABLED"
  }

  depends_on = [aws_config_configuration_recorder.foo]
}
```

## GuardDuty
`aws_guardduty_detector`: `enable` padrão true (false suspende e mantém os dados); `finding_publishing_frequency` (`FIFTEEN_MINUTES`, `ONE_HOUR`, `SIX_HOURS`; padrão 6 h). **Apagar o recurso equivale a desativar o GuardDuty na região e remove todos os findings.** `datasources` está deprecado em favor de `aws_guardduty_detector_feature`.

## AWS Backup
- `aws_backup_vault`: `name`, `kms_key_arn`, `force_destroy` (padrão false; apaga os recovery points).
- `aws_backup_plan`: `rule { rule_name, target_vault_name, schedule (cron), start_window, completion_window, lifecycle { cold_storage_after, delete_after }, copy_action }`. `delete_after` deve ser **90 dias maior** que `cold_storage_after`. `schedule_expression_timezone` padrão `Etc/UTC`.
- `aws_backup_selection`: `iam_role_arn`, `name`, `plan_id`; `resources` ou `selection_tag { type = "STRINGEQUALS", key, value }`.

```hcl
resource "aws_backup_plan" "example" {
  name = "tf_example_backup_plan"

  rule {
    rule_name         = "tf_example_backup_rule"
    target_vault_name = aws_backup_vault.test.name
    schedule          = "cron(0 12 * * ? *)"

    lifecycle {
      delete_after = 14
    }
  }
}
```

## Organizations e Security Hub (resumo)
- `aws_organizations_organization`: `feature_set` `ALL` (padrão) ou `CONSOLIDATED_BILLING`; migrar para `ALL` exige aprovação das contas-membro e deixa diff perpétuo até o passo final no console. `aws_service_access_principals` e `enabled_policy_types` exigem `ALL`.
- `aws_organizations_account`: `name`, `email` (não pode estar em outra conta AWS); apagar só remove da organização, a menos que `close_on_deletion = true`; gerenciar a partir da conta raiz da organização.
- `aws_securityhub_account`: `enable_default_standards` padrão true; destruir desabilita o Security Hub na conta; gerencia o Security Hub CSPM (o serviço unificado v2 é `aws_securityhub_account_v2`).
