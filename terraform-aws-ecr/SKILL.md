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

## 2. Código base (exemplos da documentação do provider)

```hcl
resource "aws_ecr_repository" "foo" {
  name                 = "bar"
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "example" {
  repository = aws_ecr_repository.example.name

  policy = <<EOF
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Expire images older than 14 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 14
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
EOF
}
```

`image_tag_mutability` aceita `IMMUTABLE` (o padrão do provider é `MUTABLE`). `encryption_configuration.encryption_type`: `AES256` (padrão), `KMS`, `KMS_DSSE`. Os 14 dias são do exemplo.

## 3. Armadilhas

- **Uma lifecycle policy por repositório**; combine as regras no mesmo JSON, ordenadas por `rulePriority` (fora de ordem a API reordena e o plan recria sempre). A doc recomenda o data source `aws_ecr_lifecycle_policy_document`.
- `force_delete` padrão false (o repositório com imagens não é apagado).

## 4. Checklist

- [ ] `scan_on_push = true`
- [ ] `image_tag_mutability` decidido com o usuário (`IMMUTABLE` evita sobrescrever tags)
- [ ] Lifecycle policy para limpar imagens antigas
- [ ] Criptografia escolhida (AES256 ou KMS)
