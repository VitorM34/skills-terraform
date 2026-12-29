---
name: terraform-aws-route53-acm
description: Como construir DNS e certificados TLS na AWS com Terraform do jeito certo - zona Route 53, registros (simples e alias), certificado ACM com validação por DNS e uso no load balancer ou CloudFront, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar domínio, registro DNS ou certificado HTTPS na AWS.
---

# Route 53 e ACM com Terraform

Fontes (lidas em 09/12/2026): ALB (`https-listener-certificates`), CloudFront (`r/cloudfront_distribution` notas) e o provider (`r/route53_zone`, `r/route53_record`, `r/acm_certificate`, `r/acm_certificate_validation`).

## 1. Regras da documentação

- A AWS **recomenda ACM** para certificados do ALB; certificados do ACM renovam sozinhos (renovação gerenciada começa 60 dias antes do vencimento); importados precisam de renovação manual.
- Wildcard `*.example.com` cobre um nível e **não** o apex: inclua o apex em `subject_alternative_names` se precisar dos dois.
- O certificado precisa casar com o host que o cliente pede.
- CloudFront usa certificado em **us-east-1** (o WAF de escopo CLOUDFRONT também; ver `terraform-aws-cloudfront`).

## 2. Recursos e ordem

1. `aws_route53_zone` (ou `data "aws_route53_zone"` se já existir)
2. `aws_acm_certificate` com `validation_method = "DNS"` e `lifecycle { create_before_destroy = true }` (recomendação da doc)
3. `aws_route53_record` de validação (um por `domain_validation_options`)
4. `aws_acm_certificate_validation` (é ele que **espera** a emissão; o certificado sozinho não espera)
5. Uso: `certificate_arn = aws_acm_certificate_validation.x.certificate_arn` no listener
6. Registro do site: alias para o load balancer

## 3. Código base (exemplo da documentação do provider)

```hcl
resource "aws_acm_certificate" "example" {
  domain_name       = "example.com"
  validation_method = "DNS"
}

data "aws_route53_zone" "example" {
  name         = "example.com"
  private_zone = false
}

resource "aws_route53_record" "example" {
  for_each = {
    for dvo in aws_acm_certificate.example.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  allow_overwrite = true
  name            = each.value.name
  records         = [each.value.record]
  ttl             = 60
  type            = each.value.type
  zone_id         = data.aws_route53_zone.example.zone_id
}

resource "aws_acm_certificate_validation" "example" {
  certificate_arn         = aws_acm_certificate.example.arn
  validation_record_fqdns = [for record in aws_route53_record.example : record.fqdn]
}

resource "aws_lb_listener" "example" {
  # ... other configuration ...

  certificate_arn = aws_acm_certificate_validation.example.certificate_arn
}
```

## 4. Registros

- `aws_route53_record`: `zone_id`, `name`, `type`; **exatamente um entre `records` e `alias`**. Sem alias, `ttl` e `records` são obrigatórios. Alias exige `name`, `zone_id`, `evaluate_target_health`; TTL do alias é fixo em 60 s (não informe `ttl`). Para o ALB, o alias usa `aws_lb.x.dns_name` e `aws_lb.x.zone_id` (atributos do `aws_lb`).
- `allow_overwrite` padrão false; a doc diz que não é recomendado na maioria dos ambientes (o exemplo de validação usa `true`).

## 5. Armadilhas

- `aws_route53_zone.force_destroy` apaga todos os registros, inclusive os criados fora do Terraform.
- Zona privada exige ao menos um VPC associado; não combine `vpc` inline com `aws_route53_zone_association`.
- `aws_acm_certificate_validation` não representa um objeto real na AWS (mudar ou apagar não tem efeito imediato). Timeout de criação: 75 min.

## 6. Roteamento e health check

Fontes (lidas em 28/12/2026): provider `r/route53_record`, `r/route53_health_check`, `r/route53_zone`, `r/route53domains_registered_domain`; https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html

Políticas (uma por registro, todas exigem `set_identifier`): `weighted_`, `failover_`, `latency_`, `geolocation_`, `geoproximity_`, `cidr_` e `multivalue_answer_routing_policy`. O registro `PRIMARY` só faz failover se tiver health check.

```hcl
variable "zone_id" { type = string }
variable "record_name" { type = string }
variable "primary_target" { type = string }
variable "secondary_target" { type = string }

resource "aws_route53_health_check" "primary" {
  fqdn              = var.primary_target
  type              = "HTTPS"
  port              = 443
  resource_path     = "/"
  failure_threshold = 3
  request_interval  = 30
}

resource "aws_route53_record" "primary" {
  zone_id         = var.zone_id
  name            = var.record_name
  type            = "CNAME"
  ttl             = 60
  records         = [var.primary_target]
  set_identifier  = "primary"
  health_check_id = aws_route53_health_check.primary.id

  failover_routing_policy {
    type = "PRIMARY"
  }
}

resource "aws_route53_record" "secondary" {
  zone_id        = var.zone_id
  name           = var.record_name
  type           = "CNAME"
  ttl            = 60
  records        = [var.secondary_target]
  set_identifier = "secondary"

  failover_routing_policy {
    type = "SECONDARY"
  }
}
```

## 7. Zona privada, renovação, CAA e domínio

- Zona privada: bloco `vpc` (`vpc_id`, `vpc_region`) **ou** `aws_route53_zone_association`, nunca os dois na mesma zona.
- ACM renova sozinho com validação DNS (mantenha os registros de validação) e o ARN não muda. Certificado importado não é renovado. O provider cita início da renovação 60 dias antes para certificados privados; para os públicos, confira na AWS.
- CAA: `aws_route53_record` com `type = "CAA"` (confira na AWS o valor para o ACM antes de criar: um CAA errado bloqueia a emissão).
- `aws_route53domains_registered_domain` adota um domínio existente; `destroy` só tira do state. `auto_renew` e `transfer_lock` têm padrão true.

## 8. Checklist

- [ ] Certificado ACM com validação DNS e `create_before_destroy`
- [ ] Apex e/ou wildcard cobertos conforme o domínio
- [ ] Listener usando o ARN do `aws_acm_certificate_validation`
- [ ] Registro alias para o load balancer
