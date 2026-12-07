# Servidores: Droplet, SSH key, volumes

Fonte: `docs/resources/<nome>.md` em https://github.com/digitalocean/terraform-provider-digitalocean (provider v2.109.0).

## digitalocean_droplet
- Obrigatórios: `image`, `name`, `size`. `region`: a doc a descreve como "região onde o Droplet será criado" sem marcar obrigatório/opcional.
- Opcionais: `backups` (padrão false), `backup_policy` (`plan` daily|weekly, `weekday` SUN–SAT, `hour` 0, 4, 8, 12, 16, 20), `monitoring`, `ipv6`, `vpc_uuid`, `ssh_keys`, `resize_disk` (padrão true), `tags`, `user_data` (força recriação), `volume_ids`, `droplet_agent`, `graceful_shutdown`, `public_networking`. `private_networking` está deprecado.
- Atributos: `id`, `urn`, `ipv4_address`, `ipv4_address_private`, `ipv6_address`, `status`, `disk`, `vcpus`, `price_hourly`, `price_monthly`, entre outros.
- Exemplo da doc: `image = "ubuntu-20-04-x64"`, `name = "web-1"`, `region = "nyc2"`, `size = "s-1vcpu-1gb"`.
- Não misture `volume_ids` com `digitalocean_volume_attachment` no mesmo Droplet. Alterar `ssh_keys` destrói e recria.
- Import: `terraform import digitalocean_droplet.mydroplet 100823`.

## digitalocean_ssh_key
- Obrigatórios: `name`, `public_key`. Atributos: `id`, `name`, `public_key`, `fingerprint`.
- Uso no Droplet: `ssh_keys = [digitalocean_ssh_key.default.fingerprint]`. A doc lê a chave com `file(...)`.

## digitalocean_volume
- Obrigatórios: `region`, `name`, `size` (GiB; só pode ser expandido depois de criado).
- `name`: minúsculas, letras, números e `-`, até 64 caracteres, começando por letra.
- Opcionais: `description` (máx. 1024 bytes), `snapshot_id`, `initial_filesystem_type` (xfs|ext4), `initial_filesystem_label`, `tags`.

## digitalocean_volume_attachment
- Obrigatórios: `droplet_id`, `volume_id`. Atributo: `id`.
