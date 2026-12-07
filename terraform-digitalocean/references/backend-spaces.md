# State remoto em DigitalOcean Spaces

Fonte: https://docs.digitalocean.com/products/spaces/reference/terraform-backend/ (atualizada em 22/06/2026).

Requisitos: um bucket Spaces e uma chave de acesso (access key + secret key) de Spaces.

## Credenciais

Use variáveis de ambiente (recomendado pela doc). Passar por `-backend-config` ou escrever na configuração pode gravar os valores em `.terraform` e nos planos.

```shell
export AWS_ACCESS_KEY_ID="<sua_access_key>"
export AWS_SECRET_ACCESS_KEY="<sua_secret_key>"
```

## Backend (Terraform >= 1.6.3)

```hcl
terraform {
  required_version = ">= 1.6.3"

  backend "s3" {
    endpoints = {
      s3 = "https://<regiao_do_bucket>.digitaloceanspaces.com"
    }

    bucket = "<nome_do_bucket>"
    key    = "<nome_do_arquivo_de_state>"

    skip_credentials_validation = true
    skip_requesting_account_id  = true
    skip_metadata_api_check     = true
    skip_region_validation      = true
    skip_s3_checksum            = true
    region                      = "us-east-1"
  }
}
```

- Os `skip_*` desligam validações específicas da AWS que não se aplicam ao Spaces.
- Endpoint de um bucket em NYC3: `https://nyc3.digitaloceanspaces.com`.
- `key` pode ter barras e extensão: `test/example.tfstate` grava `example.tfstate` na pasta `test`.

## Lock (Terraform ~> 1.11)

O arquivo de lock fica no mesmo bucket do state. Acrescente ao bloco `backend "s3"` acima e use `required_version = "~> 1.11"`:

```hcl
    use_lockfile = true
```

## Uso

```shell
terraform init
terraform plan
terraform apply
```

A doc exige o bucket Spaces e a chave de acesso já existentes antes de configurar o backend.

Observação de fidelidade: a página de backend S3 da HashiCorp não trata Spaces; o exemplo acima é o da própria DigitalOcean. Segundo um resumo (não texto integral) da página da HashiCorp, o suporte a armazenamentos compatíveis com S3 é "best effort".
