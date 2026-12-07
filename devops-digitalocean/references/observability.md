# Observabilidade: métricas, alertas e uptime

Fontes (lidas em 07/12/2026): https://docs.digitalocean.com/products/insights/how-to/manage-alerts/ , https://docs.digitalocean.com/products/uptime/how-to/create-alerts/ , https://docs.digitalocean.com/products/databases/postgresql/how-to/set-up-alerts/ , página de Droplet de produção, e docs do provider `monitor_alert`, `uptime_check`, `uptime_alert`.

## Métricas e alertas de Droplet

- O agente de métricas (do-agent, "Improved Metrics and monitoring", grátis) vem ligado na criação e é necessário para CPU, memória e alertas de Droplet. Métricas de plataforma e alertas de recurso são gratuitos. A página de Droplet de produção diz que ligar o monitoramento cedo ajuda a decidir como escalar.
- Provider: `monitoring = true` no Droplet; `with_droplet_agent = true` no template do autoscale.
- Regras de alerta (página de Insights): condições `>`, `>=`, `<`, `<=`, `=`, `!=`; janelas de 1, 5, 10, 15, 30 min ou 1 h; reenvio enquanto não resolver a cada 30 min, 1 h, 4 h ou nunca; canais e-mail, Slack ou webhook (webhook com autenticação básica, bearer ou payload assinado por HMAC).
- Recurso `digitalocean_monitor_alert`: `type` (ex.: `v1/insights/droplet/cpu`, `.../memory_utilization_percent`, `.../disk_utilization_percent`, `v1/insights/lbaas/droplet_health`, `v1/dbaas/alerts/cpu_alerts`), `compare` (`GreaterThan` ou `LessThan`), `value`, `window` (`5m`, `10m`, `30m`, `1h`), `entities` ou `tags`, `alerts` (e-mail e/ou Slack). Exemplo em `terraform-examples.md`.
- Doc do provider: com `tags`, um recurso recebe a política quando uma das tags listadas é adicionada a ele.

## Alertas de banco

Clusters novos já vêm com políticas padrão de CPU, memória e disco em **90%**, notificando por e-mail. Métricas disponíveis: disco, load average de 15 min, CPU, memória; janelas de 5 min, 10 min, 30 min ou 1 h. Pelo provider: tipos `v1/dbaas/alerts/*`.

## Uptime checks

- Verificam URLs, hostnames e IPs; alertas de **latência** (máx. 5.000 ms), **queda** e **expiração de certificado SSL**. Alerta de latência não dispara com endpoint inacessível: crie também o de queda.
- Preço (página de Uptime): US$ 1,00 por check por mês, com 1 check grátis por mês.
- Provider: `digitalocean_uptime_check` (`target`, `regions`, `type`) e `digitalocean_uptime_alert` (`type`: `latency`, `down`, `down_global`, `ssl_expiry`; `threshold`, `comparison`, `period`, `notifications`).

## Segredos em alertas

A URL de webhook do Slack nos exemplos é um segredo: passe por variável `sensitive` (ver `terraform-security`), não no código.
