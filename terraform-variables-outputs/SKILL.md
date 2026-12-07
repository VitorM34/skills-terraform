---
name: terraform-variables-outputs
description: Como declarar variable, output e locals em Terraform conforme a documentação da HashiCorp - type, description, default, sensitive, validation, precedência de valores, arquivos tfvars, ordem dos argumentos. Use ao criar ou revisar variáveis, saídas e valores locais de qualquer configuração ou módulo.
---

# Variáveis, outputs e locals

Fontes (docs v1.17.x): https://developer.hashicorp.com/terraform/language/values/variables , .../values/outputs , .../values/locals , Style Guide https://developer.hashicorp.com/terraform/language/style

## Variáveis (`variable`)

Regras do Style Guide:
- Pergunte se o valor muda entre deployments antes de expor como variável.
- **Toda variável tem `type` e `description`.**
- Variável opcional tem um `default` razoável.
- `sensitive = true` para senhas e chaves (o valor continua em texto puro no state).
- `validation` só para restrições realmente específicas.
- Ordem dos argumentos: `type`, `description`, `default` (opcional), `sensitive` (opcional), blocos `validation`.
- Evite exagero de variáveis e locals.

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment name"
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

Comportamento (página de variáveis):
- Sem `default`, o Terraform pergunta o valor antes do plan.
- Referência: `var.<NOME>`.
- Precedência, da maior para a menor: `-var` e `-var-file` (na ordem dada) → `*.auto.tfvars` / `*.auto.tfvars.json` (ordem léxica) → `terraform.tfvars.json` → `terraform.tfvars` → variáveis de ambiente `TF_VAR_*` → `default`.
- Variável não declarada: no `.tfvars` gera aviso; em `-var` é erro; em variável de ambiente é ignorada.
- Valores complexos em `TF_VAR_` ou `-var` usam sintaxe JSON; para legibilidade prefira `.tfvars`.
- A página manda **ignorar no controle de versão arquivos de variáveis com valores sensíveis**.
- `sensitive` oculta no CLI, mas o valor **continua no state**. `ephemeral` omite de state e plan (ver `terraform-security`).

## Outputs (`output`)

- Servem para: expor valores de módulo filho ao pai (`module.<NOME_DO_FILHO>.<OUTPUT>`), mostrar no CLI, ser lidos por outras configurações via `terraform_remote_state`, e automação.
- Style Guide: dê `description` (a doc de outputs também mostra `value` e `sensitive`). Ordem recomendada: `type`, `description`, `value`, `sensitive` (opcional). Mantenha em ordem alfabética em `outputs.tf`.
- `sensitive = true` mostra `<sensitive>` em `terraform output`; mas `terraform output -json` ou `-raw` imprimem em texto puro, e o valor fica no state.

```hcl
output "database_password" {
  description = "Auto-generated password for the RDS database instance"
  value       = aws_db_instance.main.password
  sensitive   = true
}
```

## Locals (`locals`)

- Referência: `local.<NOME>` (singular). Só valem no módulo que os define; para passar a outro módulo, use como argumento.
- Style Guide: use com parcimônia; em `locals.tf` se usados em vários arquivos, ou no topo do arquivo se só de um.
- A doc avisa que locals escondem de onde o valor vem: use para valores repetidos ou expressões complexas.

```hcl
locals {
  resource_name = "${var.project_name}-${var.environment}"
}
```
