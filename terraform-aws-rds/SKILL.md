---
name: terraform-aws-rds
description: Como construir um banco Amazon RDS (instância MySQL, PostgreSQL, MariaDB etc.) com Terraform do jeito certo - DB subnet group em 2+ AZs, security group, Multi-AZ, criptografia, backups, senha gerenciada pelo Secrets Manager fora do state, proteção contra exclusão, snapshot final, parameter group e RDS Proxy, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar uma instância RDS. Para Aurora use terraform-aws-aurora.
---

# RDS com Terraform

Fontes (lidas em 09/12/2026): RDS User Guide (`Concepts.MultiAZSingleStandby`, `USER_ReadRepl`, `USER_WorkingWithAutomatedBackups`, `USER_VPC.WorkingWithRDSInstanceinaVPC`, `Overview.Encryption`, `USER_DeleteInstance`, `CHAP_BestPractices`, `CHAP_BestPractices.Security`, `rds-secrets-manager`, `rds-proxy`), AWS Prescriptive Guidance Terraform (`security.html`) e o provider (`r/db_instance`, `r/db_subnet_group`, `r/db_parameter_group`, `r/db_proxy*`).

## 1. Regras da documentação

| Tema | Regra |
|---|---|
| Rede | DB subnet group com subnets em **ao menos 2 AZs** (uma por AZ, mesmo em Single-AZ); `publicly_accessible = false`; acesso pelo SG da aplicação |
| Alta disponibilidade | **Multi-AZ** (standby síncrono em outra AZ); **não serve leitura**; produção: a página recomenda Provisioned IOPS |
| Leitura | read replica (assíncrona, criada manualmente, pode ser em outra região) |
| Criptografia | definida **na criação**; não liga depois nem desliga; a chave KMS não muda |
| Backup | automático, com janela no menor IOPS de escrita; snapshot final ao apagar |
| Senha | **fora do state**: `manage_master_user_password = true` (guia da AWS) |
| Operação | alarmes de CPU, memória, armazenamento e replica lag; TTL de DNS no cliente < 30 s; testar failover |

## 2. Recursos e ordem

1. `aws_db_subnet_group` (subnets privadas)
2. `aws_security_group` do banco aceitando só do SG da aplicação (`terraform-aws-security-groups`)
3. `aws_db_parameter_group` (se precisar de parâmetros)
4. `aws_db_instance`
5. Opcional: `aws_db_instance` réplica (`replicate_source_db`), RDS Proxy, alarmes (`terraform-aws-cloudwatch`)

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_db_subnet_group" "default" {
  name       = "main"
  subnet_ids = [aws_subnet.frontend.id, aws_subnet.backend.id]

  tags = {
    Name = "My DB subnet group"
  }
}

resource "aws_db_instance" "default" {
  allocated_storage           = 10
  db_name                     = "mydb"
  engine                      = "mysql"
  engine_version              = "8.0"
  instance_class              = "db.t3.micro"
  manage_master_user_password = true
  username                    = "foo"
  parameter_group_name        = "default.mysql8.0"
}
```

**Não copie o exemplo básico da doc** (`password = "foobarbaz"`, `skip_final_snapshot = true`): a senha vai para o state em texto puro e o banco é apagado sem snapshot.

Argumentos que o exemplo omite e que **devem ser declarados** (padrões do provider entre parênteses):

| Argumento | Por quê |
|---|---|
| `db_subnet_group_name`, `vpc_security_group_ids` | rede privada e SG próprio |
| `multi_az = true` | alta disponibilidade (sem padrão documentado) |
| `storage_encrypted = true` (false), `kms_key_id` | só dá para definir na criação |
| `backup_retention_period` (padrão **0**; faixa 0 a 35) | a página do provider não diz o efeito do 0; declare um valor > 0 (obrigatório para réplica, baixo downtime e blue/green) e confirme o comportamento na AWS |
| `deletion_protection = true` (false) | evita exclusão acidental |
| `final_snapshot_identifier` | obrigatório porque `skip_final_snapshot` é false |
| `publicly_accessible = false` (false) | deixar explícito |

## 4. Senha gerenciada e RDS Proxy

- `manage_master_user_password`: o RDS guarda a senha no Secrets Manager, com **rotação a cada 7 dias por padrão**; não combina com `password`/`password_wo`; a chave KMS não pode ser trocada depois; **não permite read replica** quando a fonte gerencia credenciais (exceto SQL Server e Db2) nem Blue/Green. Alternativa: `password_wo` + `password_wo_version` (write-only, Terraform 1.11+).
- **RDS Proxy** (`aws_db_proxy` + `aws_db_proxy_default_target_group` + `aws_db_proxy_target`): agrupa conexões e mantém conexões durante failover; só o writer; mesmo VPC, não público; até 20 proxies por conta; instruções > 16 KB fixam a sessão. Use `replace_triggered_by` apontando para o `id` do proxy nos recursos de target (doc do provider).

## 5. Armadilhas do provider

- **Usuário e senha ficam em texto puro no state** quando usados; `password` também pode aparecer em logs.
- `aws_db_parameter_group`: `apply_method` padrão `immediate` gera diff perpétuo com parâmetros padrão da AWS (use `pending-reboot` ou remova); mudar `family` recria (use `create_before_destroy` + `name_prefix`).
- `apply_immediately = true` pode causar breve downtime; remover `replicate_source_db` promove a réplica.
- Trocar o plano (classe) substitui nós e pode cortar conexões brevemente; aumentar só armazenamento não corta.
- `delete_automated_backups` tem padrão true no provider; a página da AWS de exclusão trata a retenção de backups automáticos como opcional ("retain automated backups"): decida isso com o usuário antes de apagar a instância.

## 6. Checklist

- [ ] Subnet group privado em 2+ AZs, SG aceitando só da aplicação
- [ ] `manage_master_user_password = true`
- [ ] `multi_az`, `storage_encrypted`, `backup_retention_period`, `deletion_protection`, `final_snapshot_identifier` declarados
- [ ] Alarmes de CPU, memória, disco e replica lag
- [ ] Sem `password` no código nem em `.tfvars` versionado
