---
name: terraform-aws-cloudfront
description: Como construir Amazon CloudFront e AWS WAF com Terraform do jeito certo - distribuição com origem S3 privada por Origin Access Control, HTTPS para o visitante, certificado em us-east-1, cache policy e web ACL do WAF, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar CDN, site estático em S3 ou WAF na AWS.
---

# CloudFront e WAF com Terraform

Fontes (lidas em 09/12/2026): CloudFront Developer Guide (`private-content-restricting-access-to-s3`, `using-https` (visão geral), `cache-key-understand-cache-policy`), WAF (`aws-managed-rule-groups` (visão geral); a página `web-acl-association` veio vazia) e o provider (`r/cloudfront_distribution`, `r/cloudfront_origin_access_control`, `r/wafv2_web_acl` (cortada, resto por resumo), `r/wafv2_web_acl_association`).

## 1. Regras da documentação

- **Origem S3 privada**: use **OAC** (Origin Access Control), recomendado em vez de OAI; bucket com bucket owner enforced; OAC **não** serve para endpoint de website; assinatura `always`; a política do bucket permite `cloudfront.amazonaws.com` com condição `AWS:SourceArn` da distribuição; com SSE-KMS, a key policy precisa permitir o CloudFront.
- **Cache policy**: min TTL vale mesmo com `no-cache` se > 0; max TTL só com `Cache-Control`/`Expires`; os três em 0 desligam o cache.
- **WAF**: regras gerenciadas da AWS devem ser testadas antes em não produção e não substituem a segurança própria; uma distribuição padrão tem um web ACL; o CloudFront deixa passar se o WAF der erro interno.

## 2. Argumentos do provider

- `aws_cloudfront_distribution`: obrigatórios `default_cache_behavior`, `enabled`, `origin`, `restrictions`, `viewer_certificate`. `viewer_protocol_policy` (`redirect-to-https` ou `https-only` para HTTPS); `viewer_certificate.minimum_protocol_version` padrão **`TLSv1`** (declare uma versão mais nova); `ssl_support_method` (`sni-only`, `vip`, `static-ip`); `origin_access_control_id` na origem S3; `web_acl_id` com o ARN do WAFv2 de escopo `CLOUDFRONT` (criado em **us-east-1**); `price_class`; `http_version` padrão `http2`. Implantar leva cerca de 15 min.
- `aws_cloudfront_origin_access_control`: `name`, `origin_access_control_origin_type = "s3"`, `signing_behavior = "always"`, `signing_protocol = "sigv4"`.
- `aws_wafv2_web_acl`: `default_action`, `scope` (`CLOUDFRONT` ou `REGIONAL`; recria se mudar), `visibility_config` (três campos). Com regras em `aws_wafv2_web_acl_rule`, use `lifecycle { ignore_changes = [rule] }`. `rate_based_statement` exige `limit`.
- `aws_wafv2_web_acl_association`: para ALB e outros regionais; **não** para CloudFront (use `web_acl_id`).

## 3. Ordem

1. Bucket S3 privado (`terraform-aws-s3`)
2. Certificado ACM em us-east-1 (`terraform-aws-route53-acm`; provider com `alias` para us-east-1)
3. `aws_cloudfront_origin_access_control`
4. `aws_wafv2_web_acl` (escopo `CLOUDFRONT`, us-east-1) se houver WAF
5. `aws_cloudfront_distribution`
6. Política do bucket permitindo o CloudFront (condição `AWS:SourceArn`)
7. Registro alias no Route 53

## 4. Código base: CDN para bucket S3 privado

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "bucket_id" { type = string }
variable "bucket_arn" { type = string }
variable "bucket_regional_domain_name" { type = string }
variable "domain_name" { type = string }
variable "certificate_arn" { type = string }

variable "web_acl_arn" {
  type    = string
  default = null
}

resource "aws_cloudfront_origin_access_control" "site" {
  name                              = "site"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

resource "aws_cloudfront_distribution" "site" {
  enabled             = true
  default_root_object = "index.html"
  aliases             = [var.domain_name]
  web_acl_id          = var.web_acl_arn

  origin {
    origin_id                = "s3"
    domain_name              = var.bucket_regional_domain_name
    origin_access_control_id = aws_cloudfront_origin_access_control.site.id
  }

  default_cache_behavior {
    target_origin_id       = "s3"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true
    cache_policy_id        = "658327ea-f89d-4fab-a63d-7e88639e58f6" # Managed-CachingOptimized
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
      locations        = []
    }
  }

  viewer_certificate {
    acm_certificate_arn      = var.certificate_arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }
}

data "aws_iam_policy_document" "site" {
  statement {
    actions   = ["s3:GetObject"]
    resources = ["${var.bucket_arn}/*"]

    principals {
      type        = "Service"
      identifiers = ["cloudfront.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "AWS:SourceArn"
      values   = [aws_cloudfront_distribution.site.arn]
    }
  }
}

resource "aws_s3_bucket_policy" "site" {
  bucket = var.bucket_id
  policy = data.aws_iam_policy_document.site.json
}
```

O certificado precisa estar em **us-east-1**. Se o bucket já tem a política de TLS (`terraform-aws-s3`), junte os dois statements em um só `aws_s3_bucket_policy`. O web ACL (escopo `CLOUDFRONT`, us-east-1) entra por `web_acl_arn`; este exemplo não o cria.

## 5. Checklist

- [ ] OAC (não OAI) e bucket sem acesso público
- [ ] `viewer_protocol_policy` com HTTPS e `minimum_protocol_version` explícito
- [ ] Certificado e WAF em us-east-1
- [ ] Política do bucket com `AWS:SourceArn` da distribuição
- [ ] Regras gerenciadas do WAF testadas fora de produção
