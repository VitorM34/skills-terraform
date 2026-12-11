# Banco: RDS

Fonte: `r/db_instance`, `r/db_subnet_group`, `r/db_parameter_group` (e `r/rds_cluster`, `r/db_instance_automated_backups_replication` só em resumo) em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026).

## aws_db_instance
- Obrigatório: `instance_class`. `allocated_storage`, `engine` e `username` são obrigatórios, a menos que `snapshot_identifier`, `replicate_source_db` ou `replicate_source_db_cluster` seja usado. `username` não vale em réplica.
- `password`: obrigatório, a menos que `manage_master_user_password = true`, snapshot/réplica ou `password_wo` (write-only, exige `password_wo_version` e Terraform 1.11+).
- **Aviso da doc: todos os argumentos, inclusive usuário e senha, ficam em texto puro no state; `password` pode aparecer em logs.** `manage_master_user_password` deixa o RDS gerenciar a senha no Secrets Manager (não combina com `password` nem `password_wo`; rotação a cada 7 dias por padrão); atributo `master_user_secret`.
- Padrões: `backup_retention_period` **0** (faixa 0 a 35; precisa ser maior que 0 para fonte de réplica, atualização de baixo downtime ou blue/green); `deletion_protection` false; `skip_final_snapshot` false (**então `final_snapshot_identifier` é obrigatório**); `storage_encrypted` false; `publicly_accessible` false; `auto_minor_version_upgrade` true; `apply_immediately` false (true pode causar breve downtime); `copy_tags_to_snapshot` false; `delete_automated_backups` true; `monitoring_interval` 0; `multi_az` sem padrão documentado.
- `storage_encrypted` é ignorado em réplica entre regiões: use `kms_key_id`. Remover `replicate_source_db` promove a réplica a instância independente.
- Atualizações de baixo downtime (blue/green): só MySQL, MariaDB e PostgreSQL, com backups ligados e sem réplicas.
- Associação: `db_subnet_group_name`, `vpc_security_group_ids`, `parameter_group_name`.
- Timeouts: criar 40 m, atualizar 80 m, apagar 60 m.

## aws_db_subnet_group
- Obrigatório: `subnet_ids`. `name` ou `name_prefix`; `description` padrão "Managed by Terraform".

## aws_db_parameter_group
- Obrigatório: `family` (força recriação). `parameter { name, value, apply_method }`: `apply_method` `immediate` por padrão no provider ou `pending-reboot`.
- Diffs perpétuos: o `apply_method` padrão do provider difere do dos parâmetros padrão da AWS. Soluções da doc: remover o parâmetro padrão, mudar o valor ou usar `pending-reboot`. Para recriar, use `create_before_destroy` com nome diferente (por exemplo `name_prefix`). `skip_destroy` remove do state sem apagar.

## aws_rds_cluster (resumo)
Aurora e Multi-AZ DB cluster. `engine` obrigatório (`aurora-mysql`, `aurora-postgresql`, `mysql`, `postgres`); `backup_retention_period` padrão 1; mesmos avisos de senha no state; `final_snapshot_identifier` omitido significa **sem snapshot final**.
