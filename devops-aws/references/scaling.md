# Escalar: Auto Scaling Group e Application Load Balancer

Fontes (docs.aws.amazon.com, lidas em 09/12/2026): EC2 Auto Scaling User Guide (`launch-templates`, `as-scaling-target-tracking`, `ec2-auto-scaling-default-instance-warmup`, `ec2-auto-scaling-scaling-cooldowns`, `ec2-auto-scaling-health-checks`, `health-check-grace-period`, `asg-capacity-limits`, `auto-scaling-benefits`, `asg-instance-refresh`) e ELB Application Load Balancer (`introduction`, `application-load-balancers`, `load-balancer-target-groups`, `target-group-health-checks`, `load-balancer-listeners`, `https-listener-certificates`, `load-balancer-update-security-groups`, `load-balancer-cloudwatch-metrics`). A página "Auto Scaling best practices" veio **vazia**: não há regras dela aqui.

## Launch template e ASG

- A AWS recomenda **launch templates** em vez de launch configurations; templates têm versões. Provider: `aws_launch_template` + `aws_autoscaling_group` com `launch_template { id, version }`. Para instance refresh automático, use `version = aws_launch_template.x.latest_version` (com `$Latest` o refresh não dispara, segundo o resumo da doc do provider).
- Limites: `desired_capacity` fica entre mínimo e máximo; políticas e ações agendadas respeitam esses limites. **Com políticas de scaling, omita `desired_capacity` no ASG** (nota da doc do provider).
- **Multi-AZ**: escolha VPC e subnets (cada uma numa AZ); o grupo distribui por igual e **rebalanceia** ao se recuperar uma AZ (pode passar do máximo em 10% ou 1 instância temporariamente).
- O provider não propaga `default_tags` para o ASG: use o `tag` do ASG ou o data source `aws_default_tags` com `dynamic "tag"` (guia da AWS).
- Defaults do provider para o ASG: `health_check_grace_period` 300, `wait_for_capacity_timeout` "10m", `health_check_type` "EC2" ou "ELB".

## Health checks e tempos

- Fontes de health check: EC2, ELB, VPC Lattice, EBS e custom. Instância não saudável é substituída.
- **Grace period**: 300 s no console, 0 via CLI/SDK. Muito alto reduz a eficácia do health check.
- **Cooldown padrão**: 300 s. A AWS diz para **não usar simple scaling e cooldowns**; preferir target tracking ou step scaling.
- **Default instance warmup**: não vem habilitado; a AWS "recomenda fortemente" configurá-lo para target tracking e step scaling; se não souber, comece em **300 s** e ajuste.

## Target tracking (política recomendada)

- Métricas predefinidas: `ASGAverageCPUUtilization`, `ASGAverageCPUUtilizationHighResolution`, `ASGAverageNetworkIn`, `ASGAverageNetworkOut`, `ALBRequestCountPerTarget` (exige `ResourceLabel` do target group).
- Use métricas de 1 minuto ou menos; para as de EC2, habilite **monitoramento detalhado** (padrão é 5 min).
- **Não** funcionam: RequestCount e Latency do ALB, e fila SQS sem métrica por instância.
- Valor alvo: o mais alto possível com folga razoável para picos. Escala para fora se qualquer política pede; para dentro só se todas permitem. **Não edite os alarmes do CloudWatch que o target tracking gerencia.**
- Provider: `aws_autoscaling_policy` com `policy_type = "TargetTrackingScaling"` e `target_tracking_configuration { predefined_metric_specification { ... } target_value = ... }`. A doc usa 40.0 em exemplo: é exemplo.

## Instance refresh

Padrões (CLI/SDK): mínimo saudável 90% sem instance maintenance policy; checkpoints e rollback desligados; checkpoint delay de 3600 s. No provider: `instance_refresh { strategy = "Rolling" preferences { min_healthy_percentage = 50 } triggers = ["tag"] }` é o exemplo da doc.

## Application Load Balancer

- Camada 7; algoritmo por target group: `round_robin` (padrão), `least_outstanding_requests`.
- **Pelo menos 2 subnets em AZs diferentes**; cada subnet com CIDR de ao menos **/27 e 8 IPs livres** (senão `active_impaired`). Habilite todas as AZs que têm alvos. Cross-zone fica sempre ligado no ALB.
- SG do ALB: entrada `0.0.0.0/0` na porta do listener; saída para o SG das instâncias na porta delas e do health check; permita ICMP (Path MTU Discovery).
- Atributos padrão: `deletion_protection` false, `idle_timeout` 60 s, HTTP/2 ligado, `desync_mitigation_mode` defensive.
- **Target group**: tipo (`instance`, `ip`, `lambda`) não muda depois. `deregistration_delay` 300 s (0–3600); `slow_start` desligado (30–900). Health check (padrões da AWS): protocolo HTTP, path `/`, timeout 5 s, intervalo 30 s, saudável após 5, não saudável após 2, sucesso 200 (200–499 permitido). Se todos os alvos estão não saudáveis, o ALB manda para todos (fail-open). Health check não suporta WebSocket. O provider usa padrões próprios (`healthy_threshold` 3, `unhealthy_threshold` 3, `interval` 30, `timeout` 6 para HTTP): declare explicitamente.
- **Listener HTTPS**: ao menos um certificado; a AWS recomenda **ACM** (renovação gerenciada; importado precisa de renovação manual). Wildcard `*.example.com` cobre um nível e **não** o apex. Provider: `aws_lb_listener` com `certificate_arn = aws_acm_certificate_validation.x.certificate_arn` e `ssl_policy`.
- Registro no ASG: o Auto Scaling registra e remove instâncias do target group automaticamente.

## Escala agendada e por etapas

Fontes: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html , .../as-scaling-simple-step.html , .../simple-scaling-policies.html (a página `step-scaling-policies.html` veio vazia).

- **Agendada**: cron de 5 campos; fuso padrão UTC (fusos IANA seguem o horário de verão, `Etc/UTC` não); horários de início e fim em UTC pela CLI/SDK; ações podem rodar até 2 minutos atrasadas; **limite de 125 ações agendadas por grupo**, cada uma com horário e nome únicos. Provider: `aws_autoscaling_schedule` (`min_size`, `max_size`, `desired_capacity` com padrão 0; `-1` mantém o valor).
- **Por etapas**: a página recomenda **target tracking primeiro**. Tipos de ajuste: `ChangeInCapacity`, `ExactCapacity`, `PercentChangeInCapacity` (arredondamento: acima de 1 para baixo; entre 0 e 1 vira 1; abaixo de -1 para cima). Faixas de etapa não podem se sobrepor nem ter lacunas. O warmup usa o `default instance warmup` do grupo, depois o cooldown padrão. Step scaling continua respondendo a alarmes durante a atividade; simple scaling espera o cooldown.
- Sobre "Auto Scaling best practices" e boas práticas do ALB: não encontrei páginas com esse conteúdo (a primeira veio vazia; a do ALB só traz os atributos já listados acima).

## Resumo de escolha

| Situação | O que a documentação oferece |
|---|---|
| Carga variável | ASG + target tracking (CPU ou `ALBRequestCountPerTarget`) com warmup configurado |
| Carga estável | ASG com tamanho mínimo = máximo, ainda atrás do ALB em 2+ AZs |
| Atualizar a AMI/template | launch template versionado + instance refresh |

A documentação não define um alvo universal de CPU: pergunte ao usuário ou use um valor de exemplo declarando que é exemplo.
