# Arquitetura básica que escala

Fonte: https://docs.digitalocean.com/products/droplets/getting-started/recommended-droplet-setup/index.html.md (atualizada em 04/12/2026) e as páginas citadas nas outras referências.

## Caminho de escala descrito pela documentação

A página de configuração de Droplet pronto para produção termina com o caminho de escala: **vários Droplets atrás de um load balancer**, e **armazenamento de objetos (Spaces) para arquivos estáticos**.

## Droplet pronto para produção (o que a página recomenda)

- Ubuntu LTS atual (exemplo da página: 24.04), VPC padrão, IPv6, **chave SSH** com usuário sudo não-root, sem login de root por senha.
- **Cloud firewall** liberando só SSH (TCP 22) de entrada, tudo de saída; criado por **tag** (exemplo `webserver`).
- **Backups automáticos** (semanal, diário ou várias vezes ao dia), **agente de métricas** (Improved Metrics and monitoring, grátis).
- `user_data` (cloud-init) para desabilitar senha e criar o usuário não-root.
- VPC e IPv6 ligados depois da criação exigem configuração manual e reboot: **ligue na criação**.

No provider: `digitalocean_droplet` tem `backups`, `backup_policy`, `monitoring`, `ipv6`, `vpc_uuid`, `ssh_keys`, `tags`, `user_data` (ver `terraform-digitalocean/references/compute.md`).

## Droplet privado

Droplet só com VPC, sem IP público (`public_networking = false` no provider). Acesso por **bastion**: um Droplet com IP público na mesma VPC (ou VPC pareada); SSH com `ssh -J`. NAT Gateway serve só para saída, não para SSH. Fonte: https://docs.digitalocean.com/products/droplets/how-to/create-private-droplet/ e .../connect-private-droplet/ e .../details/private-droplets/.

Limites documentados: Droplet privado aceita entrada só de load balancer regional ou global; **load balancer de rede externo (ENLB) não é suportado**; nós de DOKS são Droplets comuns, não privados.

## Ordem de montagem (dependências)

1. `digitalocean_vpc`
2. `digitalocean_firewall` (por tag) e `digitalocean_ssh_key`
3. Servidores: `digitalocean_droplet` (com `tags`, `vpc_uuid`) ou `digitalocean_droplet_autoscale`
4. `digitalocean_loadbalancer` (`droplet_tag`, `vpc_uuid`) e, se HTTPS, `digitalocean_certificate`
5. `digitalocean_database_cluster` (`private_network_uuid`) → `digitalocean_database_firewall` → `_db`, `_user`, `digitalocean_database_connection_pool`
6. `digitalocean_spaces_bucket`, `digitalocean_domain` e `digitalocean_record`
7. `digitalocean_monitor_alert` e `digitalocean_uptime_check` + `digitalocean_uptime_alert`
8. `digitalocean_project` e `digitalocean_project_resources`
