---
name: terraform-aws-sqs-sns
description: Como construir filas Amazon SQS e tópicos SNS com Terraform do jeito certo - fila com dead-letter queue, visibility timeout, retenção, criptografia, assinaturas SNS para SQS ou Lambda, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar filas, tópicos ou mensageria na AWS.
---

# SQS e SNS com Terraform

Fontes (lidas em 09/12/2026): SQS Developer Guide (`sqs-dead-letter-queues`, `sqs-visibility-timeout`; a página de boas práticas é só índice), Lambda (`best-practices`) e o provider (`r/sqs_queue`, `r/sns_topic`, `r/sns_topic_subscription`).

## 1. Regras da documentação

- **Dead-letter queue**: mesma conta e região; `maxReceiveCount` = recebimentos antes de mover; **a retenção da DLQ deve ser maior que a da fila de origem**; redrive allow policy `allowAll` (padrão), `byQueue` (até 10 ARNs) ou `denyAll`.
- **Visibility timeout**: padrão 30 s (0 a 43.200); comece curto e estenda com heartbeat; filas padrão entregam "ao menos uma vez" (há duplicatas: consumidor idempotente); FIFO bloqueia o grupo de mensagens em voo.
- **Com Lambda**: o visibility timeout da fila precisa ser ≥ timeout da função.

## 2. Argumentos do provider

- `aws_sqs_queue` (todos opcionais): `visibility_timeout_seconds` 30; `message_retention_seconds` 345.600 (4 dias; 60 a 1.209.600); `receive_wait_time_seconds` 0 (0 a 20); `delay_seconds` 0; `max_message_size` 262.144; `kms_data_key_reuse_period_seconds` 300. DLQ: `redrive_policy` (`deadLetterTargetArn`, `maxReceiveCount` inteiro) e `redrive_allow_policy`; o provider recomenda os recursos separados `aws_sqs_queue_redrive_policy` e `aws_sqs_queue_redrive_allow_policy`. **Política sem `Version "2012-10-17"` pode travar.**
- `aws_sns_topic`: `name` (FIFO termina em `.fifo`), `kms_master_key_id`.
- `aws_sns_topic_subscription`: `topic_arn`, `protocol`, `endpoint`; `raw_message_delivery` padrão false; suporte total a `sqs` e `lambda`, parcial a `email` e `http(s)`.

## 3. Código base: tópico, fila e DLQ

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

resource "aws_sqs_queue" "dlq" {
  name                      = "app-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "main" {
  name                       = "app"
  visibility_timeout_seconds = 90
  message_retention_seconds  = 345600
  receive_wait_time_seconds  = 20
  sqs_managed_sse_enabled    = true
}

resource "aws_sqs_queue_redrive_policy" "main" {
  queue_url = aws_sqs_queue.main.url

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_sqs_queue_redrive_allow_policy" "dlq" {
  queue_url = aws_sqs_queue.dlq.url

  redrive_allow_policy = jsonencode({
    redrivePermission = "byQueue"
    sourceQueueArns   = [aws_sqs_queue.main.arn]
  })
}

resource "aws_sns_topic" "events" {
  name = "app-events"
}

data "aws_iam_policy_document" "from_sns" {
  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.main.arn]

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_sns_topic.events.arn]
    }
  }
}

resource "aws_sqs_queue_policy" "main" {
  queue_url = aws_sqs_queue.main.url
  policy    = data.aws_iam_policy_document.from_sns.json
}

resource "aws_sns_topic_subscription" "main" {
  topic_arn = aws_sns_topic.events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.main.arn
}
```

Tempos e `maxReceiveCount` são de exemplo; o visibility timeout acompanha o tempo do consumidor.

## 4. Checklist

- [ ] Fila principal + DLQ com retenção maior
- [ ] Visibility timeout coerente com o consumidor
- [ ] Criptografia (KMS ou a padrão) decidida
- [ ] Política de acesso com `Version "2012-10-17"`
- [ ] Consumidor idempotente (fila padrão tem duplicatas)
