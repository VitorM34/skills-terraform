---
name: terraform-aws-alb
description: Como construir um load balancer na AWS (Elastic Load Balancing - Application Load Balancer, e notas sobre Network Load Balancer) com Terraform do jeito certo - aws_lb em 2+ AZs, security group, target group com health check, listener HTTPS com certificado ACM, redirecionamento HTTP para HTTPS, proteção contra exclusão e logs, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar ELB, ALB, NLB, target group ou listener.
---

# Load balancer (ELB/ALB) com Terraform

Fontes (lidas em 09/12/2026): ALB User Guide (`introduction`, `application-load-balancers`, `load-balancer-target-groups`, `target-group-health-checks`, `load-balancer-listeners`, `https-listener-certificates`, `load-balancer-update-security-groups`, `load-balancer-cloudwatch-metrics`) e o provider (`r/lb`, `r/lb_target_group`, `r/lb_listener`, `r/acm_certificate`, `r/acm_certificate_validation`). **Não encontrei página de "boas práticas do ALB"** nem li a documentação do NLB na AWS (só o provider).

## 1. Qual load balancer

- **ALB** (`load_balancer_type = "application"`, padrão): camada 7, HTTP/HTTPS, regras de listener; é o caso geral de aplicação web. O Auto Scaling registra e remove instâncias do target group sozinho.
- **NLB** (`"network"`): camada 4 (TCP, UDP, TLS). O ECS documenta ALB como recomendado, salvo necessidade de NLB/GWLB.
- `aws_alb*` são nomes antigos com a mesma funcionalidade de `aws_lb*`.

## 2. Regras da documentação (ALB)

- **Pelo menos 2 subnets em AZs diferentes**, cada uma com CIDR de ao menos **/27 e 8 IPs livres**; habilite todas as AZs com alvos. Público: subnets públicas; `internal = true` para interno.
- **Security group**: entrada na porta do listener; saída para o SG das instâncias na porta delas e do health check; ICMP recomendado. Os alvos aceitam **só** do SG do ALB (`terraform-aws-security-groups`).
- **HTTPS**: listener HTTPS precisa de exatamente um certificado padrão; a AWS **recomenda ACM** (renovação gerenciada). Wildcard cobre um nível e **não** o apex.
- Atributos padrão: `deletion_protection` false, `idle_timeout` 60 s, HTTP/2 ligado, `desync_mitigation_mode` defensive; cross-zone sempre ligado no ALB.
- Métricas: alarme em `UnHealthyHostCount` diferente de zero (estatística Minimum) por mais de um ponto (`terraform-aws-cloudwatch`).

## 3. Recursos e ordem

1. `aws_security_group` do ALB
2. `aws_acm_certificate` (DNS) + registros `aws_route53_record` + `aws_acm_certificate_validation` (`terraform-aws-route53-acm`)
3. `aws_lb`
4. `aws_lb_target_group` (com `health_check` explícito)
5. `aws_lb_listener` HTTPS (forward) e HTTP (redirect para HTTPS)
6. Alvos: `target_group_arns` no ASG (`terraform-aws-autoscaling`) ou `load_balancer` no serviço ECS (`terraform-aws-ecs`)

## 4. Código base: ALB público com HTTPS e redirect

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "vpc_id" { type = string }
variable "public_subnet_ids" { type = list(string) }
variable "certificate_arn" { type = string }
variable "app_security_group_id" { type = string }
variable "app_port" { type = number }

resource "aws_security_group" "alb" {
  name        = "app-alb"
  description = "Load balancer publico"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "alb" {
  for_each = toset(["80", "443"])

  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = tonumber(each.key)
  to_port           = tonumber(each.key)
}

resource "aws_vpc_security_group_egress_rule" "alb_to_app" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = var.app_security_group_id
  ip_protocol                  = "tcp"
  from_port                    = var.app_port
  to_port                      = var.app_port
}

resource "aws_lb" "app" {
  name                       = "app"
  load_balancer_type         = "application"
  security_groups            = [aws_security_group.alb.id]
  subnets                    = var.public_subnet_ids
  enable_deletion_protection = true
  drop_invalid_header_fields = true
}

resource "aws_lb_target_group" "app" {
  name     = "app"
  port     = var.app_port
  protocol = "HTTP"
  vpc_id   = var.vpc_id

  health_check {
    path                = "/"
    matcher             = "200"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 3
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09"
  certificate_arn   = var.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

`certificate_arn` vem de `aws_acm_certificate_validation` (`terraform-aws-route53-acm`). Declare `ssl_policy` sempre: o padrão do provider, `ELBSecurityPolicy-2016-08`, ainda aceita TLS 1.0 e 1.1. A AWS recomenda a política PQ acima; sem pós-quântico, use `ELBSecurityPolicy-TLS13-1-2-Res-2021-06`. Para Fargate, o target group precisa de `target_type = "ip"`.

## 5. Health check: declare explícito

| Campo | Padrão da AWS | Padrão do provider |
|---|---|---|
| intervalo | 30 s | 30 s |
| timeout | 5 s | 6 s (HTTP) |
| saudável após | 5 | 3 |
| não saudável após | 2 | 3 |
| path / sucesso | `/` / 200 | `/` / 200 |

Os padrões diferem: escreva o bloco `health_check` com os valores escolhidos. Health check não suporta WebSocket. Se todos os alvos ficam não saudáveis, o ALB manda para todos (fail-open).

## 6. Armadilhas

- Target group: `target_type` (`instance` padrão, `ip` para Fargate, `lambda`) e `port`/`protocol`/`vpc_id` forçam recriação; um target group serve **um** load balancer.
- `deregistration_delay` padrão 300 s (afeta o tempo de deploy).
- `access_logs.enabled` é false mesmo com bucket informado: declare `enabled = true`.
- Importar listener com forward exige o ARN de topo **e** o bloco `forward`.
- Certificado em uso: `lifecycle { create_before_destroy = true }` no `aws_acm_certificate` (recomendação da doc).

## 7. Checklist

- [ ] ALB em 2+ subnets públicas (/27+) de AZs diferentes
- [ ] SG do ALB e alvos aceitando só do ALB
- [ ] Listener HTTPS com ACM validado + redirect 80→443
- [ ] `ssl_policy` explícita, só TLS 1.2 e 1.3
- [ ] `health_check` explícito no target group
- [ ] `enable_deletion_protection = true` em produção
- [ ] Access logs em S3 se o usuário quiser (`enabled = true`)
