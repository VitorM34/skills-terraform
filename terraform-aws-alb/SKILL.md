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

## 4. Código base (exemplos da documentação do provider)

```hcl
resource "aws_lb" "test" {
  name               = "test-lb-tf"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.lb_sg.id]
  subnets            = [for subnet in aws_subnet.public : subnet.id]

  enable_deletion_protection = true

  access_logs {
    bucket  = aws_s3_bucket.lb_logs.id
    prefix  = "test-lb"
    enabled = true
  }

  tags = {
    Environment = "production"
  }
}

resource "aws_lb_target_group" "test" {
  name     = "tf-example-lb-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
}

resource "aws_lb_listener" "front_end" {
  load_balancer_arn = aws_lb.front_end.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-2016-08"
  certificate_arn   = "arn:aws:iam::187416307283:server-certificate/test_cert_rab3wuqwgja25ct3n4jdj2tzu4"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.front_end.arn
  }
}
```

Em produção, use `certificate_arn = aws_acm_certificate_validation.<nome>.certificate_arn` (padrão da doc do ACM). `ssl_policy = "ELBSecurityPolicy-2016-08"` é o valor do exemplo e o padrão do provider: confira a política TLS atual na AWS. Redirect HTTP→HTTPS: `default_action { type = "redirect" ... status_code = "HTTP_301" }` (a página do listener tem o exemplo completo).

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
- [ ] `health_check` explícito no target group
- [ ] `enable_deletion_protection = true` em produção
- [ ] Access logs em S3 se o usuário quiser (`enabled = true`)
