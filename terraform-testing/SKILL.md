---
name: terraform-testing
description: Validação e testes de código Terraform conforme a documentação da HashiCorp - terraform fmt, terraform validate, terraform test (.tftest.hcl, run, assert, mocks), validation de variável, precondition, postcondition e check. Use ao escrever testes para módulos ou ao montar as verificações antes de um commit.
---

# Validar e testar Terraform

Fontes (docs v1.17.x): https://developer.hashicorp.com/terraform/cli/commands/fmt , .../validate , https://developer.hashicorp.com/terraform/language/tests , .../tests/mocking , https://developer.hashicorp.com/terraform/language/checks (a página do endereço `checks` entregou o conteúdo "Validate your infrastructure"), Style Guide.

## Verificações estáticas

| Comando | O que faz |
|---|---|
| `terraform fmt -check -recursive` | `-check` sai com código não-zero e lista arquivos fora do formato; `-recursive` inclui subpastas; `-diff` mostra o que mudaria |
| `terraform init -backend=false` + `terraform validate` | sintaxe e consistência interna; não consulta serviços remotos nem state; `-json` para saída de máquina |
| TFLint | linter de terceiros citado no Style Guide (Terraform não tem linter embutido) |

## Validações dentro do código

| Recurso | Versão | Quando roda |
|---|---|---|
| `validation` em variável | 0.13+ | antes do plan; bloqueia a operação |
| `precondition` / `postcondition` | 1.2+ | pre: antes de criar; post: depois; postcondition que falha interrompe o que depende dele |
| `check` com `assert` | 1.5+ | no fim do plan/apply; falha gera **aviso** e não bloqueia |

Todas exigem `error_message`.

```hcl
check "health_check" {
  data "http" "terraform_io" {
    url = "https://www.terraform.io"
  }

  assert {
    condition     = data.http.terraform_io.status_code == 200
    error_message = "${data.http.terraform_io.url} returned an unhealthy status code"
  }
}
```

## terraform test (1.6.0+)

- Arquivos `*.tftest.hcl` ou `*.tftest.json`. Cada arquivo tem 1 ou mais blocos `run`, 0 ou 1 `test`, 0 ou 1 `variables`, 0 ou mais `provider`.
- **Por padrão cada `run` usa `command = apply` e cria infraestrutura real.** `command = plan` não cria nada (estilo teste unitário).
- Blocos `run` executam em sequência. `assert` exige `condition` e `error_message` e pode usar outputs de runs anteriores.
- `variables` no arquivo valem para todos os runs; um run pode sobrescrever.
- Bloco `module` no teste só aceita `source` e `version`, local ou registry.

```hcl
# valid_string_concat.tftest.hcl
variables {
  bucket_prefix = "test"
}

run "valid_string_concat" {
  command = plan

  assert {
    condition     = aws_s3_bucket.bucket.bucket == "test-bucket"
    error_message = "S3 bucket name did not match expected"
  }
}
```

- **Mocks (1.7.0+)**: `mock_provider "aws" {}` substitui o provider sem criar nada; atributos obrigatórios ainda precisam de valor; `override_resource`, `override_data` e `override_module` fixam valores.
- Observação de fidelidade: a parte final da página de testes (`expect_failures`, `parallel`, ordem de destruição) foi lida por resumo, não por texto integral. Releia a página antes de depender desses detalhes.
- O Style Guide recomenda escrever testes para os módulos, como em código de aplicação.
