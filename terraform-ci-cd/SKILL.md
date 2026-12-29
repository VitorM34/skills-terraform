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

## Pipeline no GitHub Actions com OIDC (sem chave fixa)

Fontes (lidas em 28/12/2026): https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws , https://docs.github.com/en/actions/reference/security/oidc , READMEs de `hashicorp/setup-terraform` e `aws-actions/configure-aws-credentials`.

### Na AWS

```hcl
variable "github_subjects" {
  type        = list(string)
  description = "Valores exatos da claim sub que podem assumir o role"
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = var.github_subjects
    }
  }
}

resource "aws_iam_role" "terraform_ci" {
  name               = "terraform-ci"
  assume_role_policy = data.aws_iam_policy_document.github_trust.json
}
```

O role nasce sem permissões: anexe só o necessário. Prefira um role de leitura para o `plan` de PR e outro de escrita para o `apply`.

**Formato da claim `sub`:** repositórios criados depois de 15/07/2026 (e renomeados ou transferidos depois disso) usam `repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/BRANCH`. Os anteriores usam `repo:OWNER/REPO:ref:refs/heads/BRANCH`. Job com `environment:` usa `...:environment:NOME`, e job de PR usa `...:pull_request`. A página não mostra o exemplo de environment com os IDs: confira o valor real do token antes de fechar a trust policy.

### Workflow

```yaml
name: terraform
on:
  pull_request:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

concurrency: terraform-prod

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_PLAN_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}
      - uses: hashicorp/setup-terraform@v4
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false -lockfile=readonly
      - run: terraform validate
      - run: terraform plan -input=false

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production # exija revisor neste environment
    steps:
      - uses: actions/checkout@v6
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_APPLY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}
      - uses: hashicorp/setup-terraform@v4
      - run: terraform init -input=false -lockfile=readonly
      - run: terraform plan -input=false -out=tfplan
      - run: terraform apply -input=false tfplan
```

Neste desenho o revisor aprova **antes** do plan do job `apply`, com base no plan do PR. Se a aprovação precisa ser sobre o plano exato, separe plan e apply em dois jobs e trate o arquivo `tfplan` como segredo. Rode o diretório do ambiente com `working-directory`. Para cadeia de suprimentos, fixe as actions por SHA.

## Ajustes de CI

Fontes: https://developer.hashicorp.com/terraform/cli/commands/init , https://developer.hashicorp.com/terraform/cli/config/config-file , https://developer.hashicorp.com/terraform/cli/config/environment-variables

- `init -lockfile=readonly`: falha em vez de mudar as versões de provider (não combina com `-upgrade`).
- `TF_INPUT=0` equivale a `-input=false`. `TF_CLI_ARGS_plan="-lock-timeout=5m"` injeta flags. `TF_VAR_nome` define variáveis.
- Cache de providers: `TF_PLUGIN_CACHE_DIR` (o diretório precisa existir; não é seguro para uso concorrente).
- Sem acesso ao registry: `init -plugin-dir=CAMINHO` ou `provider_installation` com `filesystem_mirror` ou `network_mirror`.
- HCP Terraform: bloco `cloud {}` com `TF_CLOUD_ORGANIZATION`, `TF_WORKSPACE` e `TF_TOKEN_app_terraform_io`. Em execução remota não dá para aplicar plano salvo.
