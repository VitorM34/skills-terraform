# Rede: VPC, firewall, load balancer, reserved IP

Fonte: `docs/resources/<nome>.md` em https://github.com/digitalocean/terraform-provider-digitalocean (provider v2.109.0).

## digitalocean_vpc
- Obrigatórios: `name`, `region`. Opcionais: `description` (máx. 255), `ip_range` (CIDR RFC1918; não maior que /16 nem menor que /24).
- Atributos: `id`, `urn`, `default`, `created_at`.
- Exemplo da doc: `name = "example-project-network"`, `region = "nyc3"`, `ip_range = "10.10.10.0/24"`.
- Import: por `id`.

## digitalocean_firewall
- Obrigatório: `name`. Opcionais: `droplet_ids` (máx. 10), `tags` (máx. 5), `inbound_rule`, `outbound_rule`.
- `inbound_rule`: `protocol` (tcp, udp, icmp; obrigatório), `port_range` (obrigatório para tcp/udp), `source_addresses`, `source_droplet_ids`, `source_tags`, `source_load_balancer_uids`, `source_kubernetes_ids`. `outbound_rule` é análogo com `destination_*`.
- Cada regra aceita também `action` (`allow` ou `deny`, padrão `allow`).
- Atributos: `id`, `status`, `created_at`, `pending_changes`.
- Exemplo da doc (firewall "only-22-80-and-443"): entrada tcp 22, 80, 443 e icmp; saída tcp 53, udp 53 e icmp.

## digitalocean_loadbalancer
- Obrigatórios: `name`, `region`, `forwarding_rule`.
- `forwarding_rule`: `entry_protocol`, `entry_port`, `target_protocol`, `target_port` (obrigatórios); `certificate_name`, `tls_passthrough` (padrão false).
- Opcionais principais: `size` (`lb-small` padrão, `lb-medium`, `lb-large`) ou `size_unit` (1–200); `healthcheck` (`protocol` obrigatório: http, https, tcp; `port`, `path`, `check_interval_seconds` padrão 10, `response_timeout_seconds` padrão 5, `unhealthy_threshold` padrão 3, `healthy_threshold` padrão 5); `sticky_sessions`; `redirect_http_to_https` (padrão false); `vpc_uuid`; `droplet_ids` ou `droplet_tag`; `firewall`; `domains`; `type` (REGIONAL padrão, REGIONAL_NETWORK, GLOBAL); `network` (EXTERNAL padrão, INTERNAL); `tls_cipher_policy` (DEFAULT ou STRONG).
- `algorithm` está deprecado. `certificate_id` está deprecado (use `certificate_name`).
- Atributos: `id`, `ip`, `urn`.
- A doc mostra um certificado com `lifecycle { create_before_destroy = true }`.

## digitalocean_reserved_ip
- Obrigatório: `region`. Opcional: `droplet_id`. Atributos: `ip_address`, `urn`.
- Use `droplet_id` aqui **ou** o recurso `digitalocean_reserved_ip_assignment`, não ambos.
