---
name: terraform-state-backends
description: State e backends do Terraform conforme a documentação da HashiCorp - state local e remoto, lock, bloco backend, configuração parcial, backend S3 (inclusive para armazenamento compatível com S3), workspaces e compartilhamento de dados entre configurações. Use ao configurar onde o state fica, migrar de backend, lidar com lock ou decidir entre workspaces e diretórios por ambiente.
---

# State e backends

Fontes (docs v1.17.x), em https://developer.hashicorp.com/terraform/language/ : `state`, `state/remote`, `state/locking`, `state/workspaces`, `backend`, `backend/s3`, `block/terraform`.

## State

- State guarda a ligação entre objetos remotos e recursos da configuração. Por padrão é local (`terraform.tfstate`, backup em `terraform.tfstate.backup`).
- Para times, use HCP Terraform ou backend remoto.
- **Não guarde state em controle de versão** nem em armazenamento sem lock e controle de acesso: risco de perda de dados e de expor segredos.
- State é JSON: **não edite direto**, use `terraform state`. Para ler programaticamente use `terraform output -json` e `terraform show -json`.

## Lock

- Se o backend suporta, o Terraform trava o state em toda operação que possa escrevê-lo; é automático. Se o lock falhar, o Terraform não continua.
- `-lock=false` existe, mas a doc diz que **não é recomendado**.
- `terraform force-unlock` só quando o destrave automático falhou, com muito cuidado: destravar o lock de outra pessoa pode gerar vários escritores. Exige o ID do lock.
- Nem todo backend suporta lock; a página de cada backend diz.

## Bloco backend

- Fica dentro do bloco `terraform`; **só um backend por configuração**. Padrão é `local`. Com bloco `cloud`, não pode haver `backend`.
- O bloco backend **não pode referenciar variáveis, locals ou data sources**.
- Depois de mudar o backend, rode `terraform init` de novo. Não commite `.terraform/`. A doc recomenda fortemente **fazer backup manual do `terraform.tfstate` antes de migrar**.
- **Credenciais**: use variáveis de ambiente ou arquivos de credencial convencionais, não valores na configuração. Valores via `-backend-config` ou escritos no código vão em texto puro para `.terraform/terraform.tfstate` e para os arquivos de plano.
- **Configuração parcial**: deixe argumentos de fora e informe no init: `-backend-config=PATH` (arquivo; padrão de nome sugerido `*.NOME.tfbackend`) ou `-backend-config="KEY=VALUE"` (a doc avisa que o histórico do shell guarda isso, então não use para segredos). O mínimo é `backend "consul" {}`.

## Backend S3

Página `backend/s3`. Obrigatórios: `bucket`, `key`, `region`.
- Ative **Bucket Versioning** no bucket para poder recuperar o state.
- Lock: `use_lockfile = true` (padrão `false`); grava `<key>.tflock` no bucket e exige `s3:GetObject`, `s3:PutObject` e `s3:DeleteObject` nesse arquivo. O lock via DynamoDB (`dynamodb_table`) está **deprecado**.
- `encrypt` ativa criptografia no servidor; `kms_key_id` usa KMS.
- Para serviços compatíveis com S3, a doc descreve: `endpoints = { s3 = "..." }`, `skip_credentials_validation`, `skip_region_validation`, `skip_requesting_account_id`, `skip_metadata_api_check`, `skip_s3_checksum`, `use_path_style`. A doc não traz exemplo para provedor específico: use o exemplo do próprio provedor (DigitalOcean: `terraform-digitalocean`, `references/backend-spaces.md`).

## Workspaces (CLI)

- Um backend que suporta vários workspaces permite vários states na mesma configuração; existe o `default`, que não pode ser apagado. `${terraform.workspace}` dá o nome atual.
- **Aviso da doc**: workspaces **não** são apropriados para decompor sistemas nem para deploys que precisam de credenciais e controle de acesso separados. Por isso, sem HCP Terraform, o Style Guide recomenda **um diretório por ambiente** (ver `terraform-project-structure`).

## Compartilhar dados entre configurações

Outras configurações leem os outputs da raiz via `terraform_remote_state`, mas o Style Guide recomenda evitar compartilhar o state inteiro: prefira data sources do provider (ou `tfe_outputs` no HCP Terraform).
