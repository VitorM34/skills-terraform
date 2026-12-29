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

## 4. Config que realmente grava

Fontes (lidas em 28/12/2026): provider `r/config_delivery_channel`, `r/config_configuration_recorder_status`, `r/cloudtrail`, `r/organizations_policy`, `r/organizations_policy_attachment`, `r/ssoadmin_*`, `r/backup_vault_lock_configuration`.

A ordem é recorder, delivery channel e só então o status ligado.

```hcl
variable "config_role_arn" { type = string }
variable "config_bucket" { type = string }

resource "aws_config_configuration_recorder" "main" {
  name     = "default"
  role_arn = var.config_role_arn
}

resource "aws_config_delivery_channel" "main" {
  name           = "default"
  s3_bucket_name = var.config_bucket
  depends_on     = [aws_config_configuration_recorder.main]
}

resource "aws_config_configuration_recorder_status" "main" {
  name       = aws_config_configuration_recorder.main.name
  is_enabled = true
  depends_on = [aws_config_delivery_channel.main]
}
```

## 5. CloudTrail com a política do bucket

```hcl
variable "trail_bucket_id" { type = string }
variable "trail_bucket_arn" { type = string }
variable "region" { type = string }

data "aws_caller_identity" "current" {}

locals {
  trail_arn = "arn:aws:cloudtrail:${var.region}:${data.aws_caller_identity.current.account_id}:trail/main"
}

data "aws_iam_policy_document" "trail" {
  statement {
    sid       = "AWSCloudTrailAclCheck"
    actions   = ["s3:GetBucketAcl"]
    resources = [var.trail_bucket_arn]

    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail_arn]
    }
  }

  statement {
    sid       = "AWSCloudTrailWrite"
    actions   = ["s3:PutObject"]
    resources = ["${var.trail_bucket_arn}/AWSLogs/${data.aws_caller_identity.current.account_id}/*"]

    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "s3:x-amz-acl"
      values   = ["bucket-owner-full-control"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail_arn]
    }
  }
}

resource "aws_s3_bucket_policy" "trail" {
  bucket = var.trail_bucket_id
  policy = data.aws_iam_policy_document.trail.json
}

resource "aws_cloudtrail" "main" {
  name                       = "main"
  s3_bucket_name             = var.trail_bucket_id
  is_multi_region_trail      = true
  enable_log_file_validation = true
  depends_on                 = [aws_s3_bucket_policy.trail]
}
```

## 6. Guardrails, acesso humano, backup e custo

- **SCP**: `aws_organizations_policy` (`content` em JSON, `type` padrão `SERVICE_CONTROL_POLICY`) só vale depois de `aws_organizations_policy_attachment` (`policy_id`, `target_id` de conta, OU ou raiz). O exemplo "allow all" da doc não é um guardrail. Teste em uma OU isolada antes.
- **IAM Identity Center** (acesso humano sem usuário IAM): `data "aws_ssoadmin_instances"`, `aws_ssoadmin_permission_set` (`session_duration` padrão `PT1H`), `aws_ssoadmin_managed_policy_attachment` e `aws_ssoadmin_account_assignment` (`principal_type` `USER` ou `GROUP`).
- **Vault lock**: `aws_backup_vault_lock_configuration` com `min_retention_days` e `max_retention_days`. Sem `changeable_for_days` é modo governance; com ele é modo compliance. **Antes do modo compliance, confirme na documentação da AWS o que fica irreversível** (a página do provider não avisa).
- **Custo**: `aws_budgets_budget` (exemplo em `terraform-aws-cloudwatch`).

## 7. Checklist

- [ ] CloudTrail com `enable_log_file_validation = true`
- [ ] Config com recorder iniciado (`recorder_status`)
- [ ] GuardDuty sem risco de apagar findings (nunca destruir para "desligar")
- [ ] Backup com vault criptografado e seleção por tag
- [ ] Ambientes em contas (ou backends) separados
