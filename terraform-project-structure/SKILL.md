---
name: terraform-project-structure
description: Organização de um projeto Terraform segundo o Style Guide da HashiCorp - nomes de arquivos (main.tf, variables.tf, outputs.tf, providers.tf, terraform.tf, backend.tf, locals.tf), formatação, nomes e ordem de argumentos em recursos, versões de Terraform e providers, lock file, .gitignore, estrutura de repositório e de múltiplos ambientes. Use ao criar um projeto Terraform novo ou revisar a organização de um existente.
---

# Estrutura e estilo de um projeto Terraform

Fonte principal: Style Guide, https://developer.hashicorp.com/terraform/language/style (docs v1.17.x). Onde a skill diz "o guia recomenda", a regra é dessa página.

## Nomes de arquivo

O guia recomenda:

| Arquivo | Conteúdo |
|---|---|
| `backend.tf` | configuração do backend |
| `main.tf` | todos os blocos `resource` e `data` |
| `outputs.tf` | todos os `output`, em ordem alfabética |
| `providers.tf` | todos os blocos `provider` |
| `terraform.tf` | um único bloco `terraform` com `required_version` e `required_providers` |
| `variables.tf` | todos os `variable`, em ordem alfabética |
| `locals.tf` | valores locais |
| `override.tf` | usar com parcimônia, comentando as definições originais (Terraform carrega `override.tf` e `*_override.tf` por último) |

Quando o `main.tf` ficar grande, divida por grupo lógico (o guia dá como exemplo `network.tf`, `storage.tf`, `compute.tf`). Deve ficar claro onde está cada recurso.

## Formatação

- Dois espaços por nível de indentação.
- Alinhar os `=` de argumentos de uma linha consecutivos.
- Argumentos primeiro, depois blocos aninhados, separados por uma linha em branco.
- Meta-argumentos (`count`, `for_each`) primeiro, com linha em branco depois; blocos de meta-argumento (`lifecycle`) por último.
- Blocos de nível superior separados por uma linha em branco.
- Comentários com `#`. `//` e `/* */` funcionam, mas o guia diz que não são idiomáticos.
- Rodar `terraform fmt` antes de cada commit. Ele cobre só parte das regras e só o diretório atual; use `-recursive` para subpastas. O guia sugere pre-commit hook.
- Rodar `terraform validate` (checa sintaxe e consistência interna, não valores específicos do provider).
- Terraform não tem linter embutido; o guia cita o TFLint.

```hcl
resource "aws_instance" "example" {
  # meta-argument first
  count = 2

  ami           = "abc123"
  instance_type = "t2.micro"

  primary_network_interface {
    network_interface_id = aws_network_interface.example.id
  }

  # meta-argument block last
  lifecycle {
    create_before_destroy = true
  }
}
```

O exemplo do Style Guide usa o bloco `network_interface`, marcado como obsoleto no provider AWS v6; aqui está o substituto, `primary_network_interface`.

## Nomes e ordem em recursos

- Nome único por recurso, **substantivo descritivo**, com **underscores**, **sem repetir o tipo** do recurso: `resource "aws_instance" "web_api"`, não `webAPI-aws-instance`.
- Defina data sources antes dos recursos que os usam.
- Ordem dos argumentos: 1) `count` ou `for_each`; 2) argumentos não-bloco do recurso; 3) blocos do recurso; 4) `lifecycle`, se preciso; 5) `depends_on`, se preciso.
- Use `count`/`for_each` com moderação (ver `terraform-resources`).

## Versões e lock file

- Fixe a versão do Terraform e dos providers em `terraform.tf` com `required_version` e `required_providers`; módulos do registry com `version` (ignorado em módulo local). O guia mostra versão de provider exata (`version = "5.34.0"`).
- Operadores (https://developer.hashicorp.com/terraform/language/expressions/version-constraints): `=`, `!=`, `>`, `>=`, `<`, `<=`, `~>` (só o componente mais à direita sobe: `~> 1.0.4` aceita 1.0.5 e 1.0.10, não 1.1.0).
- Boas práticas da página de constraints: **módulo reutilizável** restringe só o mínimo (`>= 0.12.0`); **módulo raiz** usa `~>` em cada provider para ter limite inferior e superior.
- `.terraform.lock.hcl` (https://developer.hashicorp.com/terraform/language/files/dependency-lock): criado/atualizado no `terraform init`, **deve ir para o controle de versão**. Só rastreia providers, não módulos. `terraform init -upgrade` ignora as seleções gravadas. Para gravar checksums de várias plataformas: `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 ...` (a página lista `linux_arm64`, `linux_amd64`, `darwin_amd64`, `windows_amd64` no exemplo).

## .gitignore

Não commitar: `terraform.tfstate` e `terraform.tfstate.*`, `.terraform.tfstate.lock.info`, o diretório `.terraform`, planos salvos com `-out`, arquivos `.tfvars` com dados sensíveis.
Sempre commitar: todos os `.tf`, `.terraform.lock.hcl`, o `.gitignore` e um `README.md` com o que o código faz, entradas e saídas.

## Repositório e ambientes

- Guarde a **configuração da infraestrutura separada do código dos módulos**; um módulo por repositório é a recomendação. Monorepo é alternativa, com a ressalva de CI/CD ter de mirar diretórios alterados e perder controle de acesso granular.
- Repositório de módulo se chama `terraform-<PROVEDOR>-<NOME>` (ex.: `terraform-aws-ec2-instance`).
- Módulos locais ficam em `./modules/<nome_do_modulo>`.
- A branch `main` é a fonte da verdade de todos os ambientes. O guia recomenda GitHub flow (branch curta, PR, revisão, merge).
- **Sem HCP Terraform / Terraform Enterprise**: "use modules para encapsular a configuração e um diretório por ambiente":

```text
.
├── modules
│   ├── compute/main.tf
│   ├── database/main.tf
│   └── network/main.tf
├── dev
│   ├── backend.tf
│   ├── main.tf
│   └── variables.tf
├── prod
│   ├── backend.tf
│   ├── main.tf
│   └── variables.tf
└── staging
    ├── backend.tf
    ├── main.tf
    └── variables.tf
```

- Evite compartilhar o state inteiro entre configurações; use data sources do provider (ou `tfe_outputs` no HCP Terraform). Ver `terraform-state-backends`.
- Políticas ficam em repositório separado do código Terraform (recomendação do guia).
