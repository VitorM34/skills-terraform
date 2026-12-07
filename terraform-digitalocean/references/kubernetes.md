# Kubernetes (DOKS)

Fonte: `docs/resources/kubernetes_cluster.md` e `kubernetes_node_pool.md` em https://github.com/digitalocean/terraform-provider-digitalocean (provider v2.109.0). A página do cluster é longa: para os argumentos de plugins e opções avançadas, leia-a diretamente.

## digitalocean_kubernetes_cluster
- Obrigatórios: `name`, `region`, `version`, `node_pool`.
- `node_pool`: `name` e `size` obrigatórios; `node_count`; campos de autoscale (`auto_scale`, `min_nodes`, `max_nodes`); `tags`, `labels`, `taint`.
- Opcionais principais: `vpc_uuid`, `auto_upgrade`, `surge_upgrade` (padrão true), `ha` (padrão true a partir da 1.36.0), `maintenance_policy` (`day` e `start_time` obrigatórios), `registry_integration` (padrão false), `tags`, `control_plane_firewall` (`enabled`, `allowed_addresses`), `destroy_all_associated_resources`, `kubeconfig_expire_seconds` (sem valor ou 0 = 7 dias).
- `create` tem timeout padrão de 30 minutos.
- Atributos: `id`, `endpoint`, `status`, `ipv4_address`, `kube_config.0` (`raw_config`, `host`, `cluster_ca_certificate`, `token`, `client_key`, `client_certificate`, `expires_at`), `urn`.
- Exemplo básico da doc: `name = "foo"`, `region = "nyc1"`, `version = "latest"`, `node_pool` "worker-pool" com `size = "s-2vcpu-2gb"` e `node_count = 3`. Para auto upgrade, a doc obtém a versão de `data.digitalocean_kubernetes_versions`.
- `kube_config` contém token e certificados: ficam no state (ver `terraform-security`).
- Import: o node pool padrão precisa da tag `terraform:default-node-pool`; depois importe pelo `id` do cluster. Pools adicionais são importados como `digitalocean_kubernetes_node_pool`.

## digitalocean_kubernetes_node_pool
- Obrigatórios: `cluster_id`, `name`, `size`. Opcionais: `node_count`, `auto_scale`, `min_nodes`, `max_nodes`, `tags`, `labels`, `taint`.
- Atributos: `id`, `actual_node_count`, `nodes`, `taint`. Timeout de criação padrão: 30 minutos.
- Exemplo da doc de autoscale: `size = "s-1vcpu-2gb"`, `min_nodes = 1`, `max_nodes = 5`.
- Um pool com a tag `terraform:default-node-pool` não pode ser importado por este recurso.
