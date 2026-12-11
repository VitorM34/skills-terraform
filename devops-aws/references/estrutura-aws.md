# Estrutura, credenciais e state na AWS

Fonte: AWS Prescriptive Guidance "Best practices for using the Terraform AWS Provider", https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/ (`security.html`, `backend.html`, `structure.html`, `best-practices-for-testing.html`, `version.html`, `community.html`), lida em 09/12/2026. Os exemplos do guia usam **Terraform 1.11+ e AWS Provider 6.x**. Regras gerais da HashiCorp continuam valendo (`terraform-project-structure`, `terraform-state-backends`).

## Credenciais (página `security.html`)

- **Roles em vez de usuários IAM**; sem chaves de longo prazo. Local: `aws sso login` (IAM Identity Center) ou `aws login`; use `assume_role` com `session_name`; escolha o perfil por `AWS_PROFILE` e **não coloque `profile` no provider de código compartilhado**.
- EC2/CodeBuild: role da instância ou do projeto. HCP Terraform: credenciais dinâmicas (OIDC). **GitHub Actions: OIDC, com a trust policy restringindo `token.actions.githubusercontent.com:sub`**; GitLab: OIDC restringindo `sub`.
- Moderar privilégio: comece com política vazia e adicione; IAM Access Analyzer para gerar políticas; valide políticas no pipeline (`aws accessanalyzer validate-policy`).
- **Conta errada**: defina `allowed_account_ids` em todo bloco `provider "aws"` (`forbidden_account_ids` onde uma configuração roda em várias contas).
- Chaves de acesso com mais de 90 dias devem ser revogadas (relatórios de credenciais do IAM).

## State no S3 (página `backend.html`)

- S3 como backend para a maioria. **`use_lockfile = true`** (Terraform 1.11+; `required_version = ">= 1.11"`); `dynamodb_table` está deprecado. Migração: definir os dois, `terraform init -reconfigure`, depois remover `dynamodb_table`. O lock é o objeto `<key>.tflock`; `-lock-timeout` espera o lock.
- Bloco de exemplo da página: `encrypt = true`, `kms_key_id`, `use_lockfile = true`. `kms_key_id` é ignorado sem `encrypt`.
- Bucket: SSE-KMS com S3 Bucket Key, política que **nega requisições sem TLS** (`aws:SecureTransport` falso), Block Public Access, Object Ownership "Bucket owner enforced", versionamento (rollback do state).
- O role do Terraform acessa só o objeto de state, o `.tflock` e a chave KMS.
- **Backends separados por ambiente, idealmente em contas separadas; evite workspaces compartilhados.** Produção somente leitura para a maioria, mudanças por CI/CD.
- CloudTrail: eventos de dados no bucket de state (não são registrados por padrão e são cobrados).

## Segredos (`security.html`)

`sensitive` **não impede** que o valor vá para o state. Use Secrets Manager com recursos efêmeros (Terraform 1.10+), argumentos write-only (1.11+), variáveis e outputs efêmeros; para RDS, `manage_master_user_password = true`. O data source do Secrets Manager grava o valor no state.

## Organização do repositório (`structure.html`)

- Arquivos: `main.tf`, `variables.tf`, `outputs.tf`, `locals.tf`, `providers.tf`, `versions.tf`, `data.tf` (opcional); `.terraform.lock.hcl` commitado nos módulos raiz; `.tfvars` só com valores não sensíveis; `tests/` com `*.tftest.hcl`; `modules/<nome>/`; `examples/<nome>/`; `scripts/`.
- **README em todo módulo**, inclusive aninhados (terraform-docs gera as tabelas).
- Variáveis: sempre `type`; `default` para o que é igual entre ambientes; **sem default** para o que depende do ambiente (ex.: `vpc_id`). Outputs referenciam atributos de recursos, não variáveis.
- Providers: só o módulo raiz declara `provider`; módulos reutilizáveis usam `required_providers` com `>=`; raiz usa `~>`. Multi-conta: `alias` + `assume_role`; no provider 6.x recursos aceitam `region` no nível do recurso.
- Nomes: snake_case; `main` ou `this` quando há um recurso do tipo; singular; sem repetir o tipo; unidades em nomes numéricos (`ram_size_gb`); booleanos com nome positivo.
- **Tags**: `default_tags` no provider. A página lista as tags obrigatórias para recursos de módulos: `Name`, `AppId`, `AppRole`, `AppPurpose`, `Environment`, `Project`, `CostCenter`. O ASG não recebe `default_tags`.
- Módulos: árvore rasa (um ou dois níveis), cada módulo com uma capacidade, sem embrulhar um só recurso, todo recurso de módulo reutilizável com ao menos um output. Fonte de módulo: registry com versão exata, Git com commit SHA completo.
- Ferramentas: `terraform fmt`, `terraform validate`, TFLint (com o ruleset AWS), pre-commit com Trivy ou Checkov e terraform-docs.
- Refatoração: `moved` (1.1+), `removed` (1.7+, `destroy = false`), `import` (1.5+).

## Versões (`version.html`)

Commitar `.terraform.lock.hcl`; em CI, `terraform init -lockfile=readonly`; `terraform providers lock -platform=...` para outras plataformas; upgrade de major em passos (último release da major atual → corrigir deprecations → mudar a constraint, ex. `~> 5.0` para `~> 6.0` → `init -upgrade` → plan → aplicar primeiro em não produção).

## Testes e drift

`terraform test` (1.6+); `mock_provider` (1.7+); testes de integração só em conta de teste dedicada com `allowed_account_ids`. Drift: `terraform plan -detailed-exitcode` agendado (0 sem mudanças, 1 falha, 2 mudanças). A página avisa que, com Terraform 1.17.0 e AWS Provider 6.70.0, `-refresh-only -detailed-exitcode` retorna 2 mesmo sem drift, e que não se deve usar `-minimal-refresh` em jobs de drift.

## Módulos da comunidade (`community.html`)

Procure módulos existentes antes de criar; fixe a versão (ou o commit SHA); selo verificado e o namespace `aws-ia` são as fontes confiáveis citadas; `terraform-aws-modules` **não** é verificado e deve ser revisado (mantenedores, releases, issues).
