# Bancos gerenciados

Fonte: `docs/resources/database_*.md` em https://github.com/digitalocean/terraform-provider-digitalocean (provider v2.109.0).

## digitalocean_database_cluster
- Obrigatórios: `name`, `engine`, `size`, `region`, `node_count`, `version`.
- Opcionais: `tags`, `private_network_uuid` (VPC), `project_id`, `eviction_policy` (Valkey), `sql_mode` (MySQL), `maintenance_window` (`day` e `hour`, obrigatórios no bloco), `storage_size_mib`, `storage_autoscale`, `backup_restore`.
- Timeouts: criar e apagar, padrão 30 minutos.
- Atributos: `id`, `urn`, `host`, `private_host`, `port`, `uri`, `private_uri`, `database`, `user`, `password`. **`password` e as URIs ficam no state** (ver `terraform-security`).
- Exemplos da doc: `engine = "pg"`, `version = "15"`, `size = "db-s-1vcpu-1gb"`, `region = "nyc1"`, `node_count = 1`; também mysql 8, valkey 8, kafka 3.5, mongodb 6 e opensearch 2.
- Kafka exige `node_count = 3`. Mudar `version` dispara upgrade major pela API.

## digitalocean_database_firewall
- Obrigatórios: `cluster_id` e `rule` (`type` e `value`). Tipos de `type`: `droplet`, `k8s`, `ip_addr`, `tag`, `app`.
- A doc mostra regra `droplet` com `value = digitalocean_droplet.web.id` e regras `ip_addr`.

## digitalocean_database_db
- Obrigatórios: `cluster_id`, `name`. Import: `<id do cluster>,<nome do db>`.

## digitalocean_database_user
- Obrigatórios: `cluster_id`, `name`. Opcionais: `mysql_auth_plugin` (`mysql_native_password` ou `caching_sha2_password`, padrão `caching_sha2_password`), `settings` com `acl` (Kafka).
- Atributos: `role`, `password`, `access_cert` e `access_key` (Kafka). Usuários novos sempre recebem a role `normal`. Em MongoDB a senha só existe na criação.
- Import: `<id do cluster>,<nome do usuário>`.
