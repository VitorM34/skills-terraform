---
name: terraform-aws-cloudwatch
description: Como construir monitoramento na AWS com Terraform do jeito certo - alarmes CloudWatch (EC2, ALB, RDS), tópico SNS para notificação, log groups com retenção e as regras de período e monitoramento detalhado, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar alarmes, métricas, logs ou notificações na AWS.
---

# CloudWatch com Terraform

Fontes (lidas em 09/12/2026): CloudWatch (`cloudwatch_concepts`, `CloudWatch_Alarms`), ALB (`load-balancer-cloudwatch-metrics`), RDS (`CHAP_BestPractices`), EC2 Auto Scaling (`as-scaling-target-tracking`) e o provider (`r/cloudwatch_metric_alarm`, `r/sns_topic`, `r/sns_topic_subscription`, `r/cloudwatch_log_group`). **Não há página de "alarmes recomendados" lida**: não invente limiares; pergunte ao usuário.

## 1. Regras da documentação

- Período padrão 60 s. **EC2 com monitoramento básico publica a cada 5 min**: alarme com período ≥ 300 s; com monitoramento detalhado, ≥ 60 s.
- Alarmes agem só em mudança sustentada de estado (OK, ALARM, INSUFFICIENT_DATA); o CloudWatch não valida as ações.
- **ALB**: alarme em `UnHealthyHostCount` diferente de zero, estatística **Minimum**, por mais de um ponto. Outras: `HealthyHostCount`, `TargetResponseTime`, `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count`.
- **RDS**: alarmes de **memória, CPU, replica lag e armazenamento** (sem limiares na página).
- **Target tracking** cria e gerencia os próprios alarmes: não os edite.

## 2. Recursos e ordem

1. `aws_sns_topic` (+ `aws_sns_topic_subscription`; e-mail tem suporte parcial e exige confirmação)
2. `aws_cloudwatch_metric_alarm` com `alarm_actions` e `ok_actions` apontando para o SNS
3. `aws_cloudwatch_log_group` com `retention_in_days`

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_sns_topic" "user_updates" {
  name = "user-updates-topic"
}

resource "aws_cloudwatch_metric_alarm" "foobar" {
  alarm_name                = "terraform-test-foobar5"
  comparison_operator       = "GreaterThanOrEqualToThreshold"
  evaluation_periods        = 2
  metric_name               = "CPUUtilization"
  namespace                 = "AWS/EC2"
  period                    = 120
  statistic                 = "Average"
  threshold                 = 80
  alarm_description         = "This metric monitors ec2 cpu utilization"
  insufficient_data_actions = []
}

resource "aws_cloudwatch_log_group" "yada" {
  name = "Yada"

  tags = {
    Environment = "production"
    Application = "serviceA"
  }
}
```

Limiar 80 e período 120 são do exemplo (e 120 s exige monitoramento detalhado na EC2). O argumento `dimensions` existe no provider (os nomes das dimensões de cada serviço não estavam nas páginas lidas: consulte a doc do namespace) e `alarm_actions` recebe o ARN do tópico SNS (`aws_sns_topic.x.arn`).

## 4. Armadilhas do provider

- `statistic` e `extended_statistic` não podem ir juntos; `metric_query` exige `metric` **ou** `expression`.
- `treat_missing_data` padrão `missing`; avalie `notBreaching` ou `breaching` conforme o alarme.
- `period`: múltiplos de 60, ou 10, 20, 30.
- `aws_cloudwatch_log_group`: `retention_in_days = 0` nunca expira; `kms_key_id` opcional.
- `aws_sns_topic_subscription`: suporte total a `sqs`, `lambda`, `sms`, `firehose`, `application`; parcial a `email` e `http(s)`.

## 5. Alarmes recomendados

Fonte (lida em 28/12/2026): https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Best_Practice_Recommended_Alarms_AWS_Services.html . "Depende" significa que a página não dá número: combine com o usuário.

| Serviço (dimensão) | Métrica | Estatística | Limiar | Período × pontos |
|---|---|---|---|---|
| EC2 (`InstanceId`) | `StatusCheckFailed` | Maximum | ≥ 1 | 300 × 2 |
| EC2 | `CPUUtilization` | Average | > 80 | 300 × 3 |
| RDS (`DBInstanceIdentifier`) | `CPUUtilization` | Average | > 90 | 60 × 5 |
| RDS | `DatabaseConnections` | Average | depende (90 a 95% do máximo) | 60 × 5 |
| RDS | `FreeableMemory` | Average | < depende | 60 × 15 |
| RDS | `FreeStorageSpace` | Minimum | < depende | 60 × 5 |
| RDS | `ReplicaLag` | Maximum | > 60 | 60 × 10 |
| ECS (`ClusterName`, `ServiceName`) | `CPUUtilization`, `MemoryUtilization` | Average | > 80 | 60 × 5 |
| Lambda (`FunctionName`) | `Errors` | Sum | > depende | 60 × 3 |
| Lambda | `Throttles` | Sum | ≥ depende | 60 × 5 |
| Lambda | `Duration` | p90 | > depende (abaixo do timeout) | 60 × 15 |
| SQS (`QueueName`) | `ApproximateAgeOfOldestMessage` | Maximum | ≥ depende (50% acima do processamento esperado) | 60 × 15 |

A página não tem seção de ALB; para ele, use a regra de `UnHealthyHostCount` acima.

## 6. Alarmes com `dimensions` e notificação

```hcl
variable "alert_email" { type = string }
variable "db_instance_id" { type = string }
variable "queue_name" { type = string }
variable "max_message_age_seconds" { type = number }
variable "alb_arn_suffix" { type = string }
variable "target_group_arn_suffix" { type = string }

resource "aws_sns_topic" "alerts" {
  name = "alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

resource "aws_cloudwatch_metric_alarm" "rds_cpu" {
  alarm_name          = "rds-cpu"
  namespace           = "AWS/RDS"
  metric_name         = "CPUUtilization"
  dimensions          = { DBInstanceIdentifier = var.db_instance_id }
  statistic           = "Average"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 5
  comparison_operator = "GreaterThanThreshold"
  threshold           = 90
  alarm_actions       = [aws_sns_topic.alerts.arn]
  ok_actions          = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "queue_age" {
  alarm_name          = "queue-age"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateAgeOfOldestMessage"
  dimensions          = { QueueName = var.queue_name }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 15
  comparison_operator = "GreaterThanOrEqualToThreshold"
  threshold           = var.max_message_age_seconds
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "alb_unhealthy" {
  alarm_name  = "alb-unhealthy-hosts"
  namespace   = "AWS/ApplicationELB"
  metric_name = "UnHealthyHostCount"
  dimensions = {
    LoadBalancer = var.alb_arn_suffix
    TargetGroup  = var.target_group_arn_suffix
  }
  statistic           = "Minimum"
  period              = 60
  evaluation_periods  = 2
  comparison_operator = "GreaterThanThreshold"
  threshold           = 0
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

A assinatura por e-mail precisa ser confirmada pelo destinatário.

## 7. Alarme composto, métrica de log e orçamento

- `aws_cloudwatch_composite_alarm`: `alarm_rule` como `ALARM(a) OR ALARM(b)` junta vários alarmes em um aviso; `actions_suppressor` segura o aviso enquanto outro alarme está ativo.
- `aws_cloudwatch_log_metric_filter`: transforma linhas de log em métrica (`pattern`, `log_group_name`, `metric_transformation`), porque alarme não lê log direto.
- Anomalia: `metric_query` com `ANOMALY_DETECTION_BAND(m1)` e `threshold_metric_id`, sem `threshold`.
- Painel: `aws_cloudwatch_dashboard` com `dashboard_body` em JSON.

```hcl
variable "budget_email" { type = string }
variable "monthly_limit_usd" { type = string }

resource "aws_budgets_budget" "monthly" {
  name         = "monthly"
  budget_type  = "COST"
  limit_amount = var.monthly_limit_usd
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = [var.budget_email]
  }
}
```

## 8. Checklist

- [ ] SNS para notificação
- [ ] Alarmes de `UnHealthyHostCount` (ALB) e de CPU, memória, disco e replica lag (RDS), com limiares combinados com o usuário
- [ ] Período compatível com o tipo de monitoramento da EC2
- [ ] Log groups com retenção definida
