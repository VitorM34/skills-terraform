---
name: terraform-digitalocean
description: Criar infraestrutura na DigitalOcean com Terraform usando o provider oficial digitalocean/digitalocean - configuração do provider e autenticação, VPC, Droplets, firewall, load balancer, bancos gerenciados, Kubernetes (DOKS), Spaces, DNS, volumes, projetos e state remoto em Spaces. Use sempre que a tarefa criar, alterar ou revisar Terraform para a DigitalOcean (ex.: /terraform digitalocean ...).
---

# Terraform na DigitalOcean

> Esta skill é a **referência de recursos** (argumentos de cada recurso). Para projetar e montar uma infraestrutura completa que escala, use `/devops digitalocean ...` (`devops-digitalocean`), que consulta esta referência.

Fonte: documentação do provider em https://github.com/digitalocean/terraform-provider-digitalocean/tree/main/docs (a página do Terraform Registry não renderiza sem JavaScript, então usamos o mesmo conteúdo no GitHub) e https://docs.digitalocean.com/reference/terraform/reference/ . Referência gerada a partir do provider **v2.109.0** (20/11/2026). Regras gerais de Terraform vêm das skills `terraform-*`; aqui fica só o que é da DigitalOcean.

Não use argumento que não esteja nas referências. Em dúvida, leia a página do recurso em `docs/resources/<nome>.md` do repositório do provider.

## Provider e autenticação

```hcl
terraform {
  required_providers {
    digitalocean = {
      source  = "digitalocean/digitalocean"
      version = "~> 2.0"
    }
  }
}

provider "digitalocean" {
  # token vem de DIGITALOCEAN_TOKEN (não escreva o token no código)
}
```

| Argumento | Padrão / variável de ambiente |
|---|---|
| `token` (obrigatório) | `DIGITALOCEAN_TOKEN`, depois `DIGITALOCEAN_ACCESS_TOKEN` |
| `spaces_access_id` | `SPACES_ACCESS_KEY_ID` |
| `spaces_secret_key` | `SPACES_SECRET_ACCESS_KEY` |
| `api_endpoint` | `DIGITALOCEAN_API_URL` (padrão `https://api.digitalocean.com`) |
| `spaces_endpoint` | `SPACES_ENDPOINT_URL` (padrão `https://{{.Region}}.digitaloceanspaces.com`) |
| `requests_per_second` | `DIGITALOCEAN_REQUESTS_PER_SECOND` (padrão 0.0, desligado) |
| `http_retry_max` | `DIGITALOCEAN_HTTP_RETRY_MAX` (padrão 4) |

- Token e chaves de Spaces: **sempre por variável de ambiente**, nunca no código (ver `terraform-security`).
- Versão mínima do Terraform para o provider: a página não informa. Se o projeto usa backend Spaces, a DigitalOcean exige Terraform >= 1.6.3 (1.11+ para `use_lockfile`).

## Onde achar cada recurso

| Assunto | Recursos | Referência |
|---|---|---|
| Rede | `digitalocean_vpc`, `digitalocean_firewall`, `digitalocean_loadbalancer`, `digitalocean_reserved_ip` | `references/network.md` |
| Servidores | `digitalocean_droplet`, `digitalocean_ssh_key`, `digitalocean_volume`, `digitalocean_volume_attachment` | `references/compute.md` |
| Kubernetes | `digitalocean_kubernetes_cluster`, `digitalocean_kubernetes_node_pool` | `references/kubernetes.md` |
| Bancos | `digitalocean_database_cluster`, `_db`, `_user`, `_firewall` | `references/databases.md` |
| Objetos, DNS, projetos | `digitalocean_spaces_bucket`, `digitalocean_domain`, `digitalocean_record`, `digitalocean_project`, `digitalocean_project_resources` | `references/spaces-dns-projects.md` |
| State remoto | backend `s3` apontando para Spaces | `references/backend-spaces.md` |

## Padrão de um projeto (aplicando as skills gerais)

1. Estrutura e nomes: `terraform-project-structure` (um diretório por ambiente, módulos em `modules/`).
2. Um módulo por assunto (rede, banco, compute), compostos no diretório do ambiente: `terraform-modules`.
3. VPC primeiro; Droplets, clusters Kubernetes, load balancers e bancos recebem o `id` da VPC (`vpc_uuid`; no banco o argumento é `private_network_uuid`).
4. State remoto em Spaces com lock: `references/backend-spaces.md`.
5. Antes de entregar: `terraform fmt -check -recursive`, `terraform validate`, `terraform plan`. **Não rode `apply` sem o usuário pedir**: Droplets, bancos e clusters geram cobrança.

## Cuidados que a documentação do provider destaca

- Droplet: não combine `volume_ids` no Droplet com `digitalocean_volume_attachment` no mesmo Droplet (drift constante). Mudar `ssh_keys` destrói e recria.
- Reserved IP: use `droplet_id` no próprio recurso **ou** o recurso `digitalocean_reserved_ip_assignment`, não os dois.
- Banco: mudar `version` dispara upgrade de versão major pela API; o campo `password` é atributo exportado (fica no state, ver `terraform-security`).
- Kubernetes: ao importar, o node pool padrão precisa da tag `terraform:default-node-pool`.
- Spaces: `versioning` não volta a "sem versionamento" depois de ativado.
