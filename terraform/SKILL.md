---
name: terraform
description: Ponto de entrada para criar infraestrutura com Terraform. Recebe a nuvem como argumento (ex.: /terraform digitalocean crie uma VPC com um droplet) e carrega as skills certas - regras gerais de Terraform (estrutura, módulos, variáveis, state, segurança, testes, CI) mais a skill do provider. Use quando o usuário chamar /terraform ou pedir para criar, alterar ou revisar infraestrutura como código com Terraform.
---

# Terraform: roteador

Esta skill **não tem regras próprias**. Ela decide quais skills aplicar. Toda regra vem da documentação oficial da HashiCorp (https://developer.hashicorp.com/terraform) e da documentação do provider; cada skill cita a página de origem.

Para **projetar e montar uma infraestrutura completa** (arquitetura, escala, rede, banco, monitoramento), use `/devops <nuvem>` (skill `devops`). `/terraform` serve para trabalhar o código Terraform em si.

## Passo 1: ler o argumento

O primeiro argumento é a nuvem. O resto é o pedido.

| Argumento | Skill do provider |
|---|---|
| `digitalocean` | `terraform-digitalocean` |
| `aws` | `terraform-aws`; se o segundo argumento for um serviço (ex.: `/terraform aws s3`), a skill `terraform-aws-<serviço>` (`vpc`, `security-groups`, `ec2`, `autoscaling`, `alb`, `ecs`, `ecr`, `eks`, `s3`, `rds`, `aurora`, `elasticache`, `iam`, `route53-acm`, `cloudwatch`, `lambda`, `cloudfront`, `sqs-sns`, `governance`) |
| `azure` | ainda não existe: avise o usuário e não invente |
| ausente | pergunte qual nuvem |

Se a nuvem não tem skill, diga isso e pergunte se o usuário quer seguir só com as regras gerais.

## Passo 2: descobrir o projeto antes de escrever

Olhe o diretório: arquivos `*.tf`, `.terraform.lock.hcl`, bloco `terraform {}` (versão exigida e providers), backend configurado, pastas `modules/` e de ambientes. **O que já existe no projeto vem primeiro.** Se não existir nada, pergunte o ambiente (dev, staging, prod) e onde o state vai ficar antes de gerar muitos arquivos.

## Passo 3: aplicar as skills gerais conforme a tarefa

| Quando a tarefa envolve… | Aplique |
|---|---|
| pastas, nomes de arquivo, formatação, nomes de recurso, versões, `.gitignore`, ambientes | `terraform-project-structure` |
| criar, reaproveitar ou refatorar módulo | `terraform-modules` |
| `variable`, `output`, `locals`, validação | `terraform-variables-outputs` |
| `count`, `for_each`, `lifecycle`, `import`, `moved` | `terraform-resources` |
| backend, state remoto, lock, workspaces | `terraform-state-backends` |
| senha, token, chave, `sensitive`, `ephemeral`, state | `terraform-security` |
| `terraform test`, `validate`, `fmt`, `check`, `precondition` | `terraform-testing` |
| pipeline, `plan`/`apply` automatizado | `terraform-ci-cd` |
| recursos da nuvem escolhida | skill do provider (Passo 1) |

## Passo 4: antes de dizer que terminou

1. `terraform fmt -check -recursive`
2. `terraform init -backend=false` e `terraform validate`
3. `terraform plan` e mostrar ao usuário o que será criado, alterado e destruído
4. **Nunca rodar `terraform apply` sem o usuário pedir.** `apply` cria recursos reais e pode gerar custo.

Fontes: https://developer.hashicorp.com/terraform/cli/commands/fmt , https://developer.hashicorp.com/terraform/cli/commands/validate , https://developer.hashicorp.com/terraform/cli/commands/plan

## Tarefas em infra que já existe

| Tarefa | Aplique |
|---|---|
| trazer recurso criado fora do Terraform | `terraform-resources` (`import` e geração de código) |
| parar de gerenciar sem destruir | `terraform-resources` (`removed`) |
| drift (`terraform plan -detailed-exitcode`: 2 indica mudanças) | `terraform-ci-cd`; mostre as diferenças antes de propor correção |
| revisar uma infra | na AWS, a seção de revisão da `devops-aws` |

Em qualquer uma, destaque no `plan` o que será destruído ou substituído antes de seguir.
