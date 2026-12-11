# Aurora, RDS Proxy, segurança do RDS e senha gerenciada

Fontes (docs.aws.amazon.com/AmazonRDS/latest/, lidas em 09/12/2026): `AuroraUserGuide/Aurora.Overview`, `Concepts.AuroraHighAvailability`, `aurora-serverless-v2` (+ `.requirements`); `UserGuide/rds-proxy`, `UsingWithRDS`, `CHAP_BestPractices.Security`, `rds-secrets-manager`. Complementa `database.md` (RDS em instância). Recursos: `terraform-aws/references/network-ops-extras.md`.

## Aurora

- O volume do cluster abrange AZs; até **15 réplicas** mais um writer; os dados são replicados de forma síncrona em 6 nós de armazenamento; réplicas usam replicação assíncrona. O endpoint do cluster aponta sempre para o writer.
- **Failover**: tipicamente abaixo de 60 s (muitas vezes abaixo de 30); sem réplicas, a recuperação leva tipicamente menos de 10 minutos. Prioridade de promoção de 0 (maior) a 15. **Recomendação: ao menos uma réplica em duas ou mais AZs.** RDS Proxy pode reduzir o tempo de failover em até 66% no Aurora Multi-AZ. Bancos globais servem a DR entre regiões.
- **Serverless v2**: escala automaticamente, cobrado por segundo; instâncias `db.serverless`; o cluster precisa de `serverlessv2_scaling_configuration` primeiro. Cada ACU tem cerca de 2 GiB de RAM. **Não suportados**: database activity streams, cluster cache management do PostgreSQL e Aurora Auto Scaling. Discrepância entre fontes: a página da AWS diz 0 a 384 ACU, a do provider diz 0 a 256.
- Defaults do provider a declarar explicitamente: `backup_retention_period` 1, `storage_encrypted` false, `deletion_protection` false.

## RDS Proxy

- Função: agrupa e compartilha conexões, enfileira ou limita o excesso, mantém conexões durante failover, exige IAM dos clientes e usa Secrets Manager ou IAM para chegar ao banco.
- Limites: 20 proxies por conta (ajustável); até 200 secrets por proxy; **só o writer (não réplicas de leitura)**; mesmo VPC e não público; um alvo de instância por proxy; **instruções acima de 16 KB fixam (pin) a sessão**; AZs sem suporte: `use1-az3` e `usw1-az2`. Não use o usuário `rdsproxyadmin`.
- PostgreSQL: porta 5432, sem filtros de session pinning e sem `CancelRequest`; mudar para SCRAM-only pode deixar o proxy indisponível por até 60 s.
- As páginas de planejamento e de boas práticas do RDS Proxy não foram lidas.

## Segurança do RDS (página de segurança)

Mecanismos: VPC, IAM, security groups, SSL/TLS, criptografia em repouso AES-256, logins do engine. Boas práticas: usuários IAM individuais (nunca o root), privilégio mínimo, rotação de credenciais, **rotação automática de segredos no Secrets Manager**, trocar a senha mestra só por console, CLI ou API (trocar por cliente SQL pode revogar privilégios), controles do Security Hub para RDS.

## Senha mestra gerenciada (`manage_master_user_password`)

- O RDS gera e guarda a senha; **rotação a cada 7 dias por padrão** (o agendamento pode mudar); apagar o banco apaga o segredo; há cobrança do Secrets Manager. A senha de rotação imediata tem sempre 28 caracteres.
- A chave KMS **não pode ser trocada** depois. Permissões: `kms:DescribeKey`, `secretsmanager:CreateSecret`, `secretsmanager:TagResource` (com CMK, também `kms:Decrypt`, `kms:GenerateDataKey`, `kms:CreateGrant`); rotação exige `secretsmanager:RotateSecret`.
- Limites: sem réplica de leitura quando a fonte gerencia credenciais (exceto SQL Server e Db2); não vale para Blue/Green nem RDS Custom. Condição IAM de enforcement: `rds:ManageMasterUserPassword`. Status do segredo: `creating`, `active`, `rotating`, `impaired`.
- Observação de fidelidade: cerca de 80% da página foi lida integralmente; o final veio por resumo e não trouxe padrões de rotação.
