# Banco gerenciado: segurança, alta disponibilidade e escala

Fontes (lidas em 07/12/2026), todas em https://docs.digitalocean.com/products/databases/ : `postgresql/concepts/best-practices/`, `postgresql/how-to/` (`manage-connection-pools`, `add-standby-nodes`, `add-read-only-nodes`, `resize`, `scale-cluster`, `secure`, `restore-from-backups`, `set-up-alerts`) e a página inicial de Databases. As páginas de detalhe são do PostgreSQL; para outros engines, leia a página equivalente antes de afirmar algo.

## Segurança

- Cluster nasce **dentro de uma VPC** por padrão. Conecte-se pela **string de conexão privada**, minimizando conexões públicas.
- **Trusted sources**: restringem quem conecta (Droplets, Kubernetes, Apps, **tags**, IP/CIDR); a página recomenda que tipicamente só os servidores da aplicação conectem. A CIDR da VPC conta como uma fonte. Limite de 100 regras; **sem IPv6**. No provider: `digitalocean_database_firewall` com `rule { type = "tag" | "droplet" | "k8s" | "ip_addr" | "app" }`.
- Criptografia em repouso (LUKS) e em trânsito (TLS). Toda conexão exige TLS; `sslmode` padrão é `require` (criptografa, não verifica o servidor); a página recomenda `verify-full`.

## Alta disponibilidade e leitura

| Recurso | O que é | Observações da doc |
|---|---|---|
| **Standby node** | cópia do primário, promovida automaticamente se o primário cai | até 2 por cluster; ao menos 1 para HA; exige plano com 2 GB de RAM ou mais; reserve ao menos 5 min para provisionar |
| **Read-only node** | réplica para escalar leitura (pode ficar em outra região) | não serve para failover; tamanho igual ou maior que o primário; replicação é eventualmente consistente |

- Sem standby o cluster **não é altamente disponível**; recuperar exige reprovisionar. Com um standby ele é promovido na hora e um substituto é criado em segundo plano.
- Enviar leitura para standbys pode sobrecarregá-los e impedir que assumam o primário: use read-only nodes para leitura (best practices).
- Clientes devem **reconectar automaticamente** e respeitar o TTL do DNS, sem cachear IPs.
- **Aviso de plano (página inicial de Databases)**: desde 15/10/2026 para contas novas e 30/11/2026 para todas, PostgreSQL e MySQL **Standard Edition** não oferecem planos acima de 4 GiB de RAM nem standby e read-only nodes; clusters existentes não são afetados. Confira a edição antes de prometer standby.
- Provider: `node_count` e `size` em `digitalocean_database_cluster`; réplica em `digitalocean_database_replica` (`size` só pode aumentar no resize).

## Connection pool (PostgreSQL)

- Usa PgBouncer. O cluster oferece 25 conexões por GiB de RAM; 3 ficam reservadas para manutenção. Cada conexão direta ativa usa cerca de 10 MB de RAM. Pool ajuda com muitas conexões ociosas, número variável de conexões ou quedas por máximo de conexões.
- Modos (**não mudam depois de criado**): `transaction` (recomendado no caso geral), `session` (prepared statements, advisory locks, LISTEN/NOTIFY), `statement`.
- Tamanho: comece em cerca de metade das conexões disponíveis e ajuste (diminua se a CPU está alta, aumente se baixa). O nome do pool não pode ser editado.
- `pg_dump` via pool em modo `transaction` dá erro: rode direto no cluster.
- Provider: `digitalocean_database_connection_pool` (`mode`, `size`, `db_name`, `user`). Aplicação deve usar `private_uri` do pool.

## Resize e backups

- Resize de CPU/RAM/disco a qualquer momento. Trocar o plano substitui nós e pode interromper conexões brevemente; **só aumentar armazenamento não interrompe**. Redução exige uso projetado de disco ≤ 80% do destino e respeitar mínimo/máximo de armazenamento do plano.
- Backups automáticos **uma vez por dia, retidos 7 dias**; horário definido pela DigitalOcean. WAL é copiado a cada 5 minutos (perda total pode perder escritas recentes). Restore **cria um novo cluster**. **Destruir o cluster destrói os backups.**
- Inferência desta skill (não é texto da página): como destruir o cluster apaga os backups, um `terraform destroy` ou uma substituição do recurso destrói também os backups. Avise o usuário e, se ele quiser proteção, `lifecycle { prevent_destroy = true }` existe (ver `terraform-resources`).

## Segredos

`password`, `uri` e `private_uri` do cluster, e `password` do pool e do usuário, são atributos exportados e ficam no **state**: aplique `terraform-security` (state remoto, acesso restrito, `sensitive` em outputs).
