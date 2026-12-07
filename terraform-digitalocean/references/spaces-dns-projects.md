# Spaces, DNS e projetos

Fonte: `docs/resources/<nome>.md` em https://github.com/digitalocean/terraform-provider-digitalocean (provider v2.109.0).

## digitalocean_spaces_bucket
- Obrigatório: `name`. `region` (padrão `nyc3`) e `acl` (`private` padrão ou `public-read`) sem rótulo de obrigatório na doc; `force_destroy` padrão false.
- Opcionais: `cors_rule` (`allowed_methods` e `allowed_origins` obrigatórios), `lifecycle_rule` (`enabled` obrigatório; exige pelo menos `expiration` ou `noncurrent_version_expiration`), `versioning { enabled }` (**nunca volta a "sem versionamento"**).
- Credenciais: `SPACES_ACCESS_KEY_ID` e `SPACES_SECRET_ACCESS_KEY`, ou `spaces_access_id` e `spaces_secret_key` no provider.
- Atributos: `name`, `urn`, `region`, `bucket_domain_name`, `endpoint`. Import: `region,name`.

## digitalocean_domain
- Obrigatório: `name`. Opcional: `ip_address` (cria um registro A inicial). Atributos: `id` (igual ao nome), `urn`, `ttl`.

## digitalocean_record
- Obrigatórios: `type` (A, AAAA, CAA, CNAME, MX, NS, TXT, SRV), `domain`, `value`, `name` (`@` para o apex).
- Opcionais: `port` e `weight` (SRV), `priority` (MX ou SRV), `ttl` (padrão 1800), `flags` e `tag` (CAA).
- Exemplo da doc de MX: `priority = 10`, `value = "mail.example.com."`. Import: `<domínio>,<id do registro>`.

## digitalocean_project
- Obrigatório: `name`. Opcionais: `description`, `purpose` (padrão "Web Application"), `environment` (Development, Staging, Production), `resources` (lista de URNs), `is_default` (padrão false; um projeto gerenciado pelo Terraform não pode ser o padrão).

## digitalocean_project_resources
- Obrigatórios: `project` (id) e `resources` (URNs). Sem import.
