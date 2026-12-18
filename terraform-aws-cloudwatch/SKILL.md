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

## 5. Checklist

- [ ] SNS para notificação
- [ ] Alarmes de `UnHealthyHostCount` (ALB) e de CPU, memória, disco e replica lag (RDS), com limiares combinados com o usuário
- [ ] Período compatível com o tipo de monitoramento da EC2
- [ ] Log groups com retenção definida
