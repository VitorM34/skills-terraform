# Banco na AWS: RDS

Fontes (docs.aws.amazon.com/AmazonRDS/latest/UserGuide/, lidas em 09/12/2026): `Concepts.MultiAZSingleStandby`, `USER_ReadRepl`, `USER_WorkingWithAutomatedBackups` (+ `.Retaining`), `USER_VPC.WorkingWithRDSInstanceinaVPC`, `Overview.Encryption`, `USER_DeleteInstance`, `CHAP_BestPractices`; e docs do provider `aws_db_instance`, `aws_db_subnet_group`, `aws_db_parameter_group`. A página "Security in Amazon RDS" veio vazia e a de senha gerenciada pelo Secrets Manager não foi lida na AWS (o provider documenta o argumento).

## Rede e acesso

- O VPC precisa de **2+ subnets em 2 AZs**; cada **DB subnet group** tem subnets em ao menos 2 AZs. A página recomenda uma subnet por AZ no grupo, mesmo em Single-AZ, para poder virar Multi-AZ depois, e reservar ao menos um IP livre por subnet (um /24 costuma bastar).
- Instância pública exige todas as subnets do grupo públicas (rota para internet gateway) e DNS hostnames e resolution ligados no VPC. "Public access = No" esconde da internet; o acesso também é controlado pelo security group.
- Provider: `aws_db_subnet_group` (`subnet_ids`), `publicly_accessible` (padrão false), `vpc_security_group_ids`. Referencie o SG do app como origem na porta do banco (ver `network-security.md`).

## Alta disponibilidade × leitura

| Recurso | O que é | Observações |
|---|---|---|
| **Multi-AZ (instância)** | um standby síncrono em outra AZ | dá alta disponibilidade e proteção contra falha de AZ; **não serve leitura**; replicação síncrona pode aumentar a latência de escrita; para produção a página recomenda Provisioned IOPS; a página não dá o tempo de failover |
| **Multi-AZ (cluster)** | dois standbys que atendem leitura | descrito na página-índice |
| **Read replica** | cópia assíncrona somente leitura | escala leitura, relatórios e DR; **criada manualmente, o RDS não escala réplicas sozinho**; pode ficar em outra região; cobrada como uma instância |

- Provider: `multi_az` (a doc não dá padrão), réplica com `replicate_source_db`; remover `replicate_source_db` de uma réplica gerenciada a **promove a instância independente**.
- Boas práticas (`CHAP_BestPractices`): alarmes de memória, CPU, replica lag e armazenamento; escalar antes de atingir o limite; backups automáticos com janela no menor IOPS de escrita; **TTL de DNS no cliente abaixo de 30 s** (o IP muda no failover); **testar failover**; drivers AWS reduzem o tempo de failover; PostgreSQL: não desligar o autovacuum.

## Backups e exclusão

- Backups automáticos são snapshots incrementais da instância; manuais: até 100 por região e não somem com a instância. A página não dá retenção padrão nem máxima. **O provider documenta `backup_retention_period` de 0 a 35 com padrão 0 (a página do provider não explica o efeito do 0)**: declare um valor explícito. Deve ser maior que 0 para ter réplica, atualização com baixo downtime ou blue/green.
- `deletion_protection` (padrão false no provider; ligado por padrão no console) impede apagar. Ao apagar, o snapshot final é opcional na AWS; no provider `skip_final_snapshot` padrão false, então **`final_snapshot_identifier` é obrigatório**. Backups automáticos retidos: até 40 por região.

## Criptografia

- Em repouso (AES-256): **definida na criação**, não dá para ligar depois nem desligar; a chave KMS não muda depois. Para criptografar uma instância existente, copie um snapshot como criptografado e restaure. Réplica criptografada na mesma região usa a mesma chave.
- Provider: `storage_encrypted` (padrão false), `kms_key_id`.

## Senha e state

- `aws_db_instance` armazena **todos os argumentos, inclusive usuário e senha, em texto puro no state**; `password` também pode aparecer em logs.
- Alternativas do provider: **`manage_master_user_password = true`** (o RDS guarda a senha no Secrets Manager; não combina com `password`; rotação a cada 7 dias por padrão segundo a doc) ou `password_wo` + `password_wo_version` (write-only, Terraform 1.11+). Guia da AWS: use `manage_master_user_password` onde suportado e mantenha segredos fora do state. Ver `terraform-security`.

## Parameter group

`aws_db_parameter_group` exige `family`; mudar força recriação, então use `create_before_destroy` com `name_prefix`. O `apply_method` padrão do provider é `immediate` e gera diffs perpétuos com parâmetros de default da AWS: use `pending-reboot` ou remova o parâmetro.

## Provider: outros defaults

`auto_minor_version_upgrade` true, `apply_immediately` false (true pode causar breve downtime), `monitoring_interval` 0, `performance_insights_retention_period` 7. Timeouts: create 40 m, update 80 m, delete 60 m.
