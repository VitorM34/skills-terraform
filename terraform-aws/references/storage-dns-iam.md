# S3, DNS, certificados, IAM, KMS, alarmes

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026).

## S3
- **aws_s3_bucket**: `bucket` (minúsculas, até 63 caracteres; aleatório se omitido), `force_destroy` (padrão false; apagar remove todos os objetos, inclusive com lock, sem recuperação), `object_lock_enabled`, `tags`. Argumentos inline deprecados (`acl`, `cors_rule`, `lifecycle_rule`, `logging`, `policy`, `server_side_encryption_configuration`, `versioning`, `website` e outros): use os recursos `aws_s3_bucket_*`.
- **aws_s3_bucket_public_access_block**: `bucket` obrigatório; `block_public_acls`, `block_public_policy`, `ignore_public_acls`, `restrict_public_buckets` (todos com padrão **false**: defina-os como true). `skip_destroy` deixa o bloqueio sem apagar no `destroy`.
- **aws_s3_bucket_versioning**: `versioning_configuration.status` (`Enabled`, `Suspended`, `Disabled`; `Disabled` só ao criar ou importar bucket sem versionamento). Apagar o recurso suspende o versionamento.
- **aws_s3_bucket_server_side_encryption_configuration**: uma `rule`; `sse_algorithm` (`AES256`, `aws:kms`, `aws:kms:dsse`); `kms_master_key_id` só com `aws:kms`. Destruir o recurso volta à criptografia padrão do S3.

## Route 53 e ACM
- **aws_route53_zone**: `name` obrigatório; `force_destroy` apaga todos os registros, inclusive os criados fora do Terraform; zona privada exige ao menos um VPC associado; não combine `vpc` inline com `aws_route53_zone_association`.
- **aws_route53_record**: `zone_id`, `name`, `type` obrigatórios; `ttl` e `records` obrigatórios para registros sem alias; **exatamente um entre `records` e `alias`**; alias tem TTL fixo de 60 s (omita `ttl`); `allow_overwrite` padrão false ("não recomendado na maioria dos ambientes").
- **aws_acm_certificate**: `domain_name`, `validation_method` (`DNS` ou `EMAIL`). A doc recomenda `create_before_destroy = true`. Renovação gerenciada começa 60 dias antes do vencimento. O recurso não espera a emissão: use `aws_acm_certificate_validation` (timeout de criação 75 m; `validation_record_fqdns` só para DNS).

## IAM, KMS e segredos
- **aws_iam_role**: `assume_role_policy` obrigatório (a doc recomenda `jsonencode()` ou `aws_iam_policy_document`); `inline_policy` e `managed_policy_arns` estão deprecados e são incompatíveis com `aws_iam_role_policy` e `aws_iam_role_policy_attachment`.
- **aws_iam_instance_profile**: `role` (nome do role), `name` ou `name_prefix`.
- **aws_iam_role_policy_attachment**: `role` e `policy_arn`; conflita com `aws_iam_policy_attachment`.
- **aws_kms_key**: `deletion_window_in_days` 7 a 30 (padrão 30); `enable_key_rotation` padrão false; `rotation_period_in_days` 90 a 2560; não defina a policy inline e com `aws_kms_key_policy` ao mesmo tempo; toda chave precisa de key policy.
- **aws_secretsmanager_secret**: gerencia só os metadados; valor em `aws_secretsmanager_secret_version`, rotação em `aws_secretsmanager_secret_rotation`; `recovery_window_in_days` padrão 30 (0 apaga sem recuperação).

## Alarmes e notificação
- **aws_cloudwatch_metric_alarm**: `alarm_name` obrigatório; `comparison_operator`, `evaluation_periods`, `period` (múltiplos de 60, ou 10, 20, 30), `statistic` ou `extended_statistic` (nunca os dois), `threshold`; `treat_missing_data` (`missing` padrão, `ignore`, `breaching`, `notBreaching`); `actions_enabled` padrão true; `metric_query` até 20 (use `metric` ou `expression`, não os dois).
- **aws_sns_topic**: `name` (1 a 256 caracteres; FIFO termina em `.fifo`), `kms_master_key_id` opcional.
