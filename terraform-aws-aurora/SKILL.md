---
name: terraform-aws-aurora
description: Como construir Amazon Aurora (MySQL ou PostgreSQL, provisionado ou Serverless v2) com Terraform do jeito certo - aws_rds_cluster com instâncias em várias AZs, prioridade de failover, senha gerenciada, criptografia, backups e RDS Proxy, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um cluster Aurora ou Multi-AZ DB cluster.
---

# Aurora com Terraform

Fontes (lidas em 09/12/2026): Aurora User Guide (`Aurora.Overview`, `Concepts.AuroraHighAvailability`, `aurora-serverless-v2`, `aurora-serverless-v2.requirements`), RDS (`rds-secrets-manager`, `rds-proxy`) e o provider (`r/rds_cluster`, `r/rds_cluster_instance`, `r/rds_cluster_parameter_group` em resumo). Para instância RDS comum: `terraform-aws-rds`.

## 1. Regras da documentação

- Volume do cluster entre AZs, replicado em 6 nós de armazenamento; até **15 réplicas** + 1 writer; o endpoint do cluster aponta sempre para o writer.
- **Failover**: tipicamente < 60 s (muitas vezes < 30); **sem réplica**, a recuperação leva tipicamente até 10 min. **Recomendação: ao menos uma réplica em duas ou mais AZs.**
- Prioridade de promoção (`promotion_tier`): 0 (maior) a 15.
- RDS Proxy pode reduzir o tempo de failover em até 66% no Aurora Multi-AZ.
- **Serverless v2**: escala sozinho, cobra por segundo; `instance_class = "db.serverless"`; o cluster precisa de `serverlessv2_scaling_configuration`; ~2 GiB de RAM por ACU; não suporta database activity streams, cluster cache management (PostgreSQL) nem Aurora Auto Scaling. Faixa: a AWS diz 0 a 384 ACU; o provider diz 0 a 256 (divergência entre fontes).
- Bancos globais para DR entre regiões.

## 2. Recursos e ordem

1. `aws_db_subnet_group` e SG (como em `terraform-aws-rds`)
2. `aws_rds_cluster_parameter_group` (se precisar)
3. `aws_rds_cluster`
4. `aws_rds_cluster_instance` × N (writer + réplicas), em AZs diferentes
5. Opcional: RDS Proxy (`aws_db_proxy_target` com `db_cluster_identifier`)

## 3. Código base: Aurora PostgreSQL Serverless v2

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "private_subnet_ids" { type = list(string) }
variable "db_security_group_id" { type = string }

resource "aws_db_subnet_group" "aurora" {
  name       = "app-aurora"
  subnet_ids = var.private_subnet_ids
}

resource "aws_rds_cluster" "main" {
  cluster_identifier          = "app"
  engine                      = "aurora-postgresql"
  engine_mode                 = "provisioned"
  master_username             = "app_admin"
  manage_master_user_password = true
  db_subnet_group_name        = aws_db_subnet_group.aurora.name
  vpc_security_group_ids      = [var.db_security_group_id]
  storage_encrypted           = true
  backup_retention_period     = 7
  deletion_protection         = true
  final_snapshot_identifier   = "app-final"

  serverlessv2_scaling_configuration {
    min_capacity = 0.5
    max_capacity = 4
  }
}

resource "aws_rds_cluster_instance" "main" {
  count = 2

  identifier         = "app-${count.index}"
  cluster_identifier = aws_rds_cluster.main.id
  instance_class     = "db.serverless"
  engine             = aws_rds_cluster.main.engine
  engine_version     = aws_rds_cluster.main.engine_version
}

output "db_secret_arn" {
  description = "Secret com a senha do usuario administrador"
  value       = aws_rds_cluster.main.master_user_secret[0].secret_arn
}
```

Para provisionado, remova `serverlessv2_scaling_configuration` e troque `instance_class`. ACU, retenção e nomes são de exemplo.

Argumentos do `aws_rds_cluster` e o que declarar:

| Argumento | Padrão do provider | Declare |
|---|---|---|
| `engine` | — | `aurora-mysql` ou `aurora-postgresql` |
| `manage_master_user_password` | — | `true` (não combina com `master_password`) |
| `master_username` | — | sim |
| `db_subnet_group_name`, `vpc_security_group_ids` | — | sim |
| `storage_encrypted` | false (provisioned) | `true` (+ `kms_key_id`) |
| `backup_retention_period` | 1 | o que o usuário quiser |
| `deletion_protection` | false | `true` em produção |
| `final_snapshot_identifier` | — | obrigatório com `skip_final_snapshot` false |
| `serverlessv2_scaling_configuration { min_capacity, max_capacity }` | — | se Serverless v2 |

O `engine_version` se atualiza no cluster, não na instância.

## 4. Armadilhas do provider

- **Usuário e senha em texto puro no state** quando usados.
- `availability_zones`: no máximo 3; o RDS atribui 3 se você der menos (diff); **não preencha por data source**; mudar força substituição.
- Deletion protection é só do cluster; para proteger instância, `lifecycle { prevent_destroy = true }`.
- Para desligar a rotação da senha gerenciada, `aws_secretsmanager_secret_rotation` precisa depender de uma instância do cluster.
- Multi-AZ DB cluster (não Aurora) só para MySQL e PostgreSQL. Timeouts de 120 min (cluster) e 90 min (instância).

## 5. Checklist

- [ ] Writer + ao menos 1 réplica em AZ diferente
- [ ] `manage_master_user_password = true`
- [ ] `storage_encrypted`, `deletion_protection`, `final_snapshot_identifier` declarados
- [ ] `promotion_tier` definido se a ordem de failover importar
- [ ] Serverless v2: faixa de ACU combinada com o usuário
