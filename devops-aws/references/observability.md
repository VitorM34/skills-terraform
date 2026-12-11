# Observabilidade: CloudWatch, ALB e RDS

Fontes (lidas em 09/12/2026): https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html , .../CloudWatch_Alarms.html , https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html , https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html , provider `aws_cloudwatch_metric_alarm` e `aws_sns_topic`. Não há página dedicada de "alarmes recomendados" nas páginas lidas: não invente limiares.

## CloudWatch

- Período padrão 60 s (valores 1, 5, 10, 30 ou múltiplos de 60; sub-minuto só para métricas customizadas de alta resolução). **EC2 com monitoramento básico publica a cada 5 min**: alarmes nele usam período de pelo menos 300 s; com monitoramento detalhado, 60 s.
- Estados do alarme: OK, ALARM, INSUFFICIENT_DATA. Alarmes só executam ações em mudança sustentada de estado (exceto ações de Auto Scaling, repetidas a cada minuto). O CloudWatch não valida as ações do alarme. Histórico de 30 dias.

## ALB

- Métricas só aparecem quando há requisições, a cada 60 s; requisições de health check ficam fora.
- Recomendação da página: monitore `UnHealthyHostCount` com a estatística **Minimum** e alarme para valores diferentes de zero por mais de um ponto; Average ou Maximum servem de alerta antecipado. Outras métricas: `HealthyHostCount`, `RequestCount`, `RequestCountPerTarget`, `TargetResponseTime`, `HTTPCode_ELB_5XX_Count`, `HTTPCode_Target_5XX_Count`, `ConsumedLCUs`.

## RDS

A página de boas práticas manda criar alarmes de **memória, CPU, replica lag e armazenamento** e usar Enhanced Monitoring para métricas do SO. Não nomeia limiares.

## Provider

`aws_cloudwatch_metric_alarm`: `alarm_name` obrigatório; `comparison_operator`, `evaluation_periods`, `metric_name`, `namespace`, `period`, `statistic` (ou `extended_statistic`, nunca os dois), `threshold`, `alarm_actions`, `ok_actions`, `treat_missing_data` (padrão `missing`), `datapoints_to_alarm`, `dimensions`. Notificação: `aws_sns_topic` (`name`) referenciado em `alarm_actions`. Exemplo da doc em `terraform-examples.md`.
