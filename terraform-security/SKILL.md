---
name: terraform-security
description: Tratamento de dados sensíveis em Terraform conforme a documentação da HashiCorp - sensitive, ephemeral, write-only arguments, segredos no state e em planos, credenciais de provider e backend. Use ao lidar com senha, token, chave de acesso, ou ao revisar se um segredo pode vazar no state, no plan ou no repositório.
---

# Segurança e dados sensíveis

Fontes (docs v1.17.x): https://developer.hashicorp.com/terraform/language/manage-sensitive-data , https://developer.hashicorp.com/terraform/language/state , https://developer.hashicorp.com/terraform/language/style (seção Secrets management), https://developer.hashicorp.com/terraform/language/backend

## O que cada mecanismo faz

| Mecanismo | Versão | Efeito |
|---|---|---|
| `sensitive = true` (variable/output) | 0.15+ | oculta no CLI e na UI; expressões que usam o valor também ficam sensíveis. **O valor continua no state e no plan** |
| `ephemeral = true` (variable, output de módulo filho, bloco `ephemeral`) | 1.10+ | o valor **não vai** para state nem plan |
| argumentos write-only (terminam em `_wo`, com par `_wo_version`) | 1.11+ | valor enviado ao provider sem ser gravado |

- `terraform output -json` e `-raw` mostram valores sensíveis em texto puro.
- `ephemeral` em output não é permitido no módulo raiz.
- Valores efêmeros só podem ser usados em: locals, variáveis `ephemeral`, outputs `ephemeral` de módulo filho, argumentos write-only, blocos `ephemeral`, configuração de provider, provisioner e connection.

```hcl
variable "api_token" {
  type      = string
  sensitive = true
  ephemeral = true
}
```

## Regras

- State local é texto puro: fora do Git. State remoto: criptografado em repouso (depende do backend), acesso restrito, logs de auditoria.
- Credenciais de backend: variáveis de ambiente, não valores na configuração nem `-backend-config` (ficam em `.terraform/` e nos planos).
- Arquivos de plano (`-out`) contêm a configuração completa e valores sensíveis em texto puro. Não dê ao arquivo sufixo `.tf`.
- `.tfvars` com segredo fica fora do controle de versão.
- Em CI: o Style Guide diz para revisar as práticas da ferramenta com valores sensíveis. Segredos passados por variável em PRs ficam expostos a quem submete o PR (tutorial de automação).
- Style Guide, sem HCP Terraform: variáveis de ambiente específicas do provider, ou Vault via provider Vault (o valor ainda é gravado em texto puro no state).
- Não use valores sensíveis em `for_each` (a doc dá erro).
