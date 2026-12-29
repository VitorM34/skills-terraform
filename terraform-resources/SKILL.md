---
name: terraform-resources
description: Meta-argumentos e blocos de ciclo de vida em Terraform conforme a documentação da HashiCorp - count, for_each, lifecycle (create_before_destroy, prevent_destroy, ignore_changes, replace_triggered_by), import e moved. Use ao repetir recursos, proteger recursos contra destruição, importar infraestrutura existente ou renomear recursos.
---

# Recursos: count, for_each, lifecycle, import, moved

Fontes (docs v1.17.x), em https://developer.hashicorp.com/terraform/language/ : `meta-arguments/count`, `meta-arguments/for_each`, `meta-arguments/lifecycle`, `block/import`, `block/moved`, e o Style Guide `style`.

## count × for_each

- Style Guide: use `count` para recursos quase idênticos, `for_each` quando argumentos precisam de valores distintos. "Meta-argumentos simplificam o código mas adicionam complexidade: use com moderação."
- Os dois **não podem ser combinados** no mesmo bloco.
- `count`: número inteiro conhecido antes das operações remotas; `count.index` começa em 0; criação condicional: `count = var.enable_metrics ? 1 : 0`.
- `for_each`: mapa ou conjunto de strings; chaves e valores precisam ser conhecidos antes do apply; funções impuras (`uuid`, `bcrypt`, `timestamp`) não servem de chave; **valor sensível não pode ser argumento de `for_each`**; lista precisa de `toset()`.

```hcl
resource "aws_iam_user" "the-accounts" {
  for_each = toset(["Todd", "James", "Alice", "Dottie"])
  name     = each.key
}
```

## lifecycle

(página `meta-arguments/lifecycle`) Os valores precisam ser literais. Exceto `create_before_destroy`, as regras não ficam gravadas no state.

| Argumento | Efeito segundo a doc |
|---|---|
| `create_before_destroy` | cria o substituto antes de destruir o antigo; verifique restrições de nome do tipo de recurso; propaga para dependências |
| `prevent_destroy` | o Terraform rejeita planos que destruiriam o objeto; a doc diz para usar com parcimônia. **Remover o recurso da configuração ainda o destrói** |
| `ignore_changes` | ignora mudanças nos atributos listados após a criação (ex.: `ignore_changes = [ tags ]`) |
| `replace_triggered_by` | força substituição quando outro recurso gerenciado muda |
| `precondition` / `postcondition` | validações com `condition` e `error_message` |

## import

(página `block/import`) Importa infraestrutura existente de forma declarativa. Argumentos: `to` (obrigatório), `id`, `identity`, `for_each`, `provider`. O `id` precisa ser conhecido na fase de plan. A doc recomenda um arquivo `imports.tf` ou deixar cada `import` ao lado do seu recurso.

```hcl
import {
  to = aws_s3_bucket.this
  id = "example-bucket"
}
```

## moved

(página `block/moved`) `from` e `to` obrigatórios; o state é renomeado antes do plan e o recurso não é destruído. Detalhes de refatoração em `terraform-modules`.

## removed: tirar do state sem destruir (1.7+)

Fonte: https://developer.hashicorp.com/terraform/language/block/removed . Apague o bloco `resource` e declare:

```hcl
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false
  }
}
```

Serve também para módulo (`from = module.nome`). Só apagar o código destrói o objeto, mesmo que ele tivesse `prevent_destroy`.

## Gerar código ao importar (1.5+, experimental)

Fonte: https://developer.hashicorp.com/terraform/language/import/generating-configuration . Escreva só o `import` e rode:

```bash
terraform plan -generate-config-out=generated.tf
```

O arquivo não pode existir. Revise o resultado e resolva os erros de argumentos conflitantes antes de aplicar.

## dynamic: blocos repetidos a partir de uma coleção

Fonte: https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks . Não gera `lifecycle` nem `provisioner`. A doc pede moderação.

```hcl
variable "vpc_id" { type = string }
variable "routes" { type = map(string) }

resource "aws_route_table" "this" {
  vpc_id = var.vpc_id

  dynamic "route" {
    for_each = var.routes

    content {
      cidr_block     = route.key
      nat_gateway_id = route.value
    }
  }
}
```

## depends_on

Use só quando a dependência não aparece em uma referência (ex.: policy do IAM que precisa existir antes do serviço). O Terraform termina todas as ações do alvo antes de começar o dependente.

## Segredos sem ir para o state (ephemeral 1.10+, write-only 1.11+)

Fontes: https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only , provider `r/secretsmanager_secret_version` e `hashicorp/random` (ephemeral `random_password`).

```hcl
ephemeral "random_password" "db" {
  length = 32
}

resource "aws_secretsmanager_secret" "db" {
  name = "app/db"
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id                = aws_secretsmanager_secret.db.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1
}
```

Aumente `_wo_version` para trocar o valor.

## Actions

Fonte: https://developer.hashicorp.com/terraform/language/invoke-actions . Blocos `action` disparados por `lifecycle { action_trigger { events = [...] actions = [...] } }`, ou sozinhos com `terraform apply -invoke=action.TIPO.NOME`. Dependem de o provider oferecer a action e substituem muitos usos de `provisioner`. As páginas lidas não informam a versão mínima: confira antes de usar.
