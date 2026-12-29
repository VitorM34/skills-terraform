---
name: terraform-aws-ecr
description: Como construir repositórios Amazon ECR com Terraform do jeito certo - repositório com scan de imagem, tags imutáveis, criptografia, lifecycle policy para expirar imagens e política de acesso, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um registro de imagens de contêiner na AWS (para ECS, EKS ou Lambda).
---

# ECR com Terraform

Fontes (lidas em 09/12/2026): ECR User Guide (`image-scanning`, `LifecyclePolicies`, `repository-policies`) e o provider (`r/ecr_repository`, `r/ecr_lifecycle_policy`).

## 1. Regras da documentação

- **Scan**: *enhanced* (Amazon Inspector, em push e contínuo, sistema e pacotes de linguagem) ou *basic* (CVE de sistema, manual ou em push). Trocar entre os dois remove os scans existentes. **No provider, sem `scan_on_push` o scan é manual.**
- **Lifecycle**: imagens expiram em até 24 h após cumprir a regra; use a pré-visualização antes; cada imagem é expirada por uma regra só; `tagPatternList` e `tagPrefixList` não andam juntos.
- **Acesso**: só a conta dona acessa por padrão; política do repositório e IAM se somam (permitido se um permite, negado se um nega); `ecr:GetAuthorizationToken` precisa vir de IAM.
- **ECS**: o *execution role* da tarefa é quem puxa a imagem (`terraform-aws-ecs`).

## 2. Código base: repositório com scan e limpeza

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

resource "aws_ecr_repository" "app" {
  name                 = "app"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

data "aws_ecr_lifecycle_policy_document" "app" {
  rule {
    priority    = 1
    description = "Expira imagens sem tag apos 14 dias"

    selection {
      tag_status   = "untagged"
      count_type   = "sinceImagePushed"
      count_unit   = "days"
      count_number = 14
    }

    action {
      type = "expire"
    }
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy     = data.aws_ecr_lifecycle_policy_document.app.json
}
```

Os 14 dias são de exemplo.

`image_tag_mutability` aceita `MUTABLE` (padrão), `IMMUTABLE`, `IMMUTABLE_WITH_EXCLUSION` e `MUTABLE_WITH_EXCLUSION`. `encryption_configuration.encryption_type`: `AES256` (padrão), `KMS`, `KMS_DSSE`. Os 14 dias são do exemplo.

## 3. Armadilhas

- **Uma lifecycle policy por repositório**; combine as regras no mesmo JSON, ordenadas por `rulePriority` (fora de ordem a API reordena e o plan recria sempre). A doc recomenda o data source `aws_ecr_lifecycle_policy_document`.
- `force_delete` padrão false (o repositório com imagens não é apagado).

## 4. Recursos de registry e repositório

Fontes (lidas em 28/12/2026): provider `r/ecr_repository_policy`, `r/ecr_registry_scanning_configuration`, `r/ecr_replication_configuration`, `r/ecr_pull_through_cache_rule`.

```hcl
variable "repository_name" { type = string }
variable "pull_account_arn" { type = string }
variable "replica_region" { type = string }
variable "account_id" { type = string }

resource "aws_ecr_registry_scanning_configuration" "main" {
  scan_type = "ENHANCED"

  rule {
    scan_frequency = "CONTINUOUS_SCAN"

    repository_filter {
      filter      = "*"
      filter_type = "WILDCARD"
    }
  }
}

resource "aws_ecr_pull_through_cache_rule" "public" {
  ecr_repository_prefix = "ecr-public"
  upstream_registry_url = "public.ecr.aws"
}

resource "aws_ecr_replication_configuration" "main" {
  replication_configuration {
    rule {
      destination {
        region      = var.replica_region
        registry_id = var.account_id
      }
    }
  }
}

data "aws_iam_policy_document" "pull" {
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability",
      "ecr:BatchGetImage",
      "ecr:GetDownloadUrlForLayer",
    ]

    principals {
      type        = "AWS"
      identifiers = [var.pull_account_arn]
    }
  }
}

resource "aws_ecr_repository_policy" "pull" {
  repository = var.repository_name
  policy     = data.aws_iam_policy_document.pull.json
}
```

As configurações de scan e replicação valem para o registry inteiro (uma por conta e região). Scan `ENHANCED` usa o Amazon Inspector, que cobra pelo scan. Há uma única política por repositório.

## 5. Checklist

- [ ] `scan_on_push = true`
- [ ] `image_tag_mutability` decidido com o usuário (`IMMUTABLE` evita sobrescrever tags)
- [ ] Lifecycle policy para limpar imagens antigas
- [ ] Criptografia escolhida (AES256 ou KMS)
