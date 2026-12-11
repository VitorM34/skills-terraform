---
name: terraform-aws-governance
description: Como construir governança e auditoria na AWS com Terraform do jeito certo - CloudTrail, AWS Config, GuardDuty, Security Hub, AWS Backup e AWS Organizations (multi-conta), seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar auditoria, conformidade, detecção de ameaças, backup centralizado ou estrutura de contas na AWS.
---

# Governança na AWS com Terraform

Fontes (lidas em 09/12/2026): whitepaper "Organizing Your AWS Environment Using Multiple Accounts", AWS Prescriptive Guidance Terraform (`backend.html`, `security.html`), EBS (`ebs-snapshots`) e o provider (`r/cloudtrail`, `r/config_configuration_recorder`, `r/config_config_rule`, `r/guardduty_detector`, `r/backup_vault`, `r/backup_plan`, `r/backup_selection`; Organizations e Security Hub em resumo). **Não li páginas da AWS sobre CloudTrail, Config, GuardDuty ou Backup em si**, nem as subpáginas dos pilares do Well-Architected (não retornaram conteúdo).

## 1. Multi-conta (whitepaper)

Conta AWS é fronteira de isolamento; a AWS recomenda **várias contas** para separar cargas de trabalho. O guia de Terraform da AWS: backends separados por ambiente, idealmente em contas separadas, e `allowed_account_ids` em cada provider. `aws_organizations_account` só é gerenciado a partir da conta raiz da organização; apagar só remove da organização, a menos que `close_on_deletion = true`.

## 2. Recursos e o que a documentação do provider exige

| Serviço | Recursos | Regras e armadilhas |
|---|---|---|
| CloudTrail | `aws_cloudtrail` + bucket S3 com política | `enable_log_file_validation` padrão **false** (o guia da AWS manda `true` para a trilha do state); `is_multi_region_trail` padrão false; `event_selector` conflita com `advanced_event_selector`; `depends_on` da política do bucket |
| Config | `aws_config_configuration_recorder` + delivery channel + `aws_config_configuration_recorder_status` + `aws_config_config_rule` | o recorder **não inicia sozinho**; regras exigem recorder (use `depends_on`) |
| GuardDuty | `aws_guardduty_detector` (+ `aws_guardduty_detector_feature`) | **apagar o detector remove todos os findings**; para pausar use `enable = false`; `datasources` deprecado |
| Security Hub | `aws_securityhub_account` | destruir desabilita o Security Hub; `enable_default_standards` padrão true |
| Backup | `aws_backup_vault` (KMS), `aws_backup_plan`, `aws_backup_selection` | `delete_after` precisa ser 90 dias maior que `cold_storage_after`; seleção por ARN ou tag; a AWS não faz backup de EBS por você |

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_cloudtrail" "example" {
  depends_on = [aws_s3_bucket_policy.example]

  name                          = "example"
  s3_bucket_name                = aws_s3_bucket.example.id
  s3_key_prefix                 = "prefix"
  include_global_service_events = false
}

resource "aws_config_config_rule" "r" {
  name = "example"

  source {
    owner             = "AWS"
    source_identifier = "S3_BUCKET_VERSIONING_ENABLED"
  }

  depends_on = [aws_config_configuration_recorder.foo]
}

resource "aws_backup_vault" "example" {
  name        = "example_backup_vault"
  kms_key_arn = aws_kms_key.example.arn
}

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

resource "aws_backup_selection" "example" {
  iam_role_arn = aws_iam_role.example.arn
  name         = "tf_example_backup_selection"
  plan_id      = aws_backup_plan.example.id

  selection_tag {
    type  = "STRINGEQUALS"
    key   = "foo"
    value = "bar"
  }
}
```

`include_global_service_events = false`, o cron e os 14 dias são do exemplo; combine com o usuário.

## 4. Checklist

- [ ] CloudTrail com `enable_log_file_validation = true`
- [ ] Config com recorder iniciado (`recorder_status`)
- [ ] GuardDuty sem risco de apagar findings (nunca destruir para "desligar")
- [ ] Backup com vault criptografado e seleção por tag
- [ ] Ambientes em contas (ou backends) separados
