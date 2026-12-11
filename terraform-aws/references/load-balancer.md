# Load balancer (ALB)

Fonte: `r/lb`, `r/lb_target_group`, `r/lb_listener` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). `aws_alb`, `aws_alb_target_group` e `aws_alb_listener` são nomes antigos com a mesma funcionalidade.

## aws_lb
- `load_balancer_type`: `application` (padrão), `network` ou `gateway`. `name`: até 32 caracteres, alfanuméricos e hífens, sem hífen no início ou no fim (gerado com prefixo `tf-lb` se omitido).
- `subnets` (ou `subnet_mapping`): para o ALB, em 2+ AZs (regra da AWS). `security_groups` (ALB e NLB). `internal` (padrão false).
- `enable_deletion_protection` (padrão false), `idle_timeout` (padrão 60, ALB), `enable_http2` (padrão true), `drop_invalid_header_fields` (padrão false), `xff_header_processing_mode` (`append` padrão), `ip_address_type` (`ipv4`, `dualstack`, `dualstack-without-public-ipv4`; LB interno só `ipv4`), `client_keep_alive` (60 a 604800; padrão 3600), `desync_mitigation_mode` (`defensive` padrão).
- `enable_cross_zone_load_balancing`: padrão false para NLB e gateway; **sempre true no ALB e não pode ser desligado**.
- `access_logs`, `connection_logs`, `health_check_logs`: `bucket` obrigatório e `enabled` é **false por padrão mesmo com bucket**.
- Atributos: `arn`, `arn_suffix`, `dns_name`, `vpc_id`, `zone_id`. Timeouts: 10 m cada.

## aws_lb_target_group
- `name` (até 32 caracteres), `port`, `protocol`, `vpc_id`: obrigatórios para `target_type` `instance` (padrão), `ip` e `alb`. `target_type` e esses argumentos forçam recriação. Alvos `ip` precisam ser RFC 1918 ou RFC 6598, nunca IPs públicos.
- `deregistration_delay` 0 a 3600 (padrão 300); `slow_start` 30 a 900 ou 0 (padrão 0); `load_balancing_algorithm_type` (`round_robin` padrão, `least_outstanding_requests`, `weighted_random`); `protocol_version` (`HTTP1` padrão, `HTTP2`, `GRPC`).
- `health_check` (padrões **do provider**, diferentes dos da AWS): `enabled` true; `healthy_threshold` 3 (2 a 10); `unhealthy_threshold` 3 (2 a 10); `interval` 30 (5 a 300); `timeout` 6 s para HTTP e 10 s para TCP/TLS/HTTPS (2 a 120); `port` `traffic-port`; `protocol` HTTP; `path` `/`; `matcher` 200 no ALB. Declare os valores explicitamente.
- `stickiness`: `type` obrigatório (`lb_cookie` ou `app_cookie` no ALB); `cookie_duration` padrão 86400.
- Atributos: `arn`, `arn_suffix`, `load_balancer_arns`.

## aws_lb_listener
- Obrigatórios: `load_balancer_arn` e um `default_action`. `protocol`: ALB `HTTP` (padrão) ou `HTTPS`. HTTPS exige exatamente um `certificate_arn` (certificados extras via `aws_lb_listener_certificate`) e `ssl_policy` (padrão do provider `ELBSecurityPolicy-2016-08`).
- `default_action.type`: `forward`, `redirect` (`status_code` `HTTP_301` ou `HTTP_302`), `fixed-response`, `authenticate-cognito`, `authenticate-oidc`, `jwt-validation`. `forward` aceita 1 a 5 `target_group` com `weight` de 0 a 999.
- A página tem exemplos de redirect (HTTP para HTTPS com `HTTP_301`), fixed-response, autenticação Cognito/OIDC e mTLS: leia o arquivo `r/lb_listener.html.markdown` para o código exato.
- Importação de listener com `forward`: informe o ARN do target group de topo **e** o bloco `forward`, ou haverá diffs.
