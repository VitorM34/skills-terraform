---
name: terraform-ci-cd
description: Como rodar Terraform em automação (CI/CD) conforme a documentação da HashiCorp - ciclo init/plan/apply, plano salvo com -out, -input=false, -detailed-exitcode, aprovação, TF_IN_AUTOMATION, plan em pull request. Use ao montar ou revisar um pipeline que executa terraform.
---

# Terraform em CI/CD

Fontes (docs v1.17.x): https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform (os endereços antigos `cli/automate` e `tutorials/automate/...` dão 404), https://developer.hashicorp.com/terraform/cli/commands/plan , https://developer.hashicorp.com/terraform/cli/commands/apply , Style Guide.

## Ciclo básico

```bash
terraform init -input=false
terraform plan -out=tfplan -input=false
# revisão humana do plano
terraform apply -input=false tfplan
```

- A doc **recomenda fortemente** state remoto com lock.
- `-auto-approve` sem plano salvo: a doc diz **"use apenas com infraestrutura não crítica"**.
- `TF_IN_AUTOMATION` (qualquer valor não vazio) reduz as sugestões de próximo comando na saída.

## Plan

- Sem `-out` o plan é especulativo. Com `-out=FILE` o plano pode ser aplicado depois; o arquivo contém a configuração completa e valores sensíveis em texto puro.
- `-input=false`: sem prompts. `-detailed-exitcode`: 0 sem mudanças, 1 erro, 2 há mudanças. `-json` implica `-input=false`.
- `-target` só "em circunstâncias excepcionais". `-refresh=false` pode produzir plano incompleto ou incorreto. `-replace=ENDEREÇO` (0.15.2+) força substituição.
- `-lock=false` não é recomendado.

## Apply

- `terraform apply [plano]`. Com plano salvo não há prompt e **não se passam outras opções de planejamento**; use `terraform show` para inspecionar antes. `-auto-approve` é ignorado com plano salvo (o arquivo conta como aprovação, inclusive para destruições).
- `-input=false` sem plano salvo nem `-auto-approve` faz o apply falhar.
- O Terraform **não faz rollback** de um apply parcial: ele registra o state, destrava e sai com erro.

## Pull requests e execução em máquinas diferentes

- Em PR, rode `terraform plan -input=false` sem `-out`. Segredos passados por variáveis ficam expostos a quem envia o PR.
- Plan e apply em máquinas diferentes: arquive o diretório de trabalho inclusive `.terraform`, extraia no mesmo caminho absoluto, mesmo SO e arquitetura, mesmos plugins. Mantenha só um plano pendente: aplicar um invalida os outros do mesmo state.
- Vários ambientes: `terraform workspace select`; a doc recomenda `TF_WORKSPACE` só para uso não interativo (mas veja a ressalva sobre workspaces em `terraform-state-backends`).
- HCP Terraform: não é possível aplicar plano salvo em operações remotas.

## Checks antes do plan

`terraform fmt -check -recursive`, `terraform init -backend=false`, `terraform validate`, TFLint (Style Guide), `terraform test` (ver `terraform-testing`). Commite `.terraform.lock.hcl` para o pipeline usar as mesmas versões de provider.
