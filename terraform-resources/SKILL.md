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
