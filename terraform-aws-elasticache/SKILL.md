---
name: terraform-aws-elasticache
description: Como construir Amazon ElastiCache (Valkey ou Redis) com Terraform do jeito certo - replication group em subnets privadas, Multi-AZ com failover automático, criptografia em trânsito e em repouso, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um cache Redis/Valkey na AWS.
---

# ElastiCache com Terraform

Fontes (lidas em 09/12/2026): ElastiCache User Guide (`AutoFailover`, `in-transit-encryption`, `at-rest-encryption`; a página `BestPractices` é só índice) e o provider (`r/elasticache_replication_group`, `r/elasticache_subnet_group`).

## 1. Regras da documentação

- **Multi-AZ recomendado**: exige réplica em outra AZ; em modo cluster, Multi-AZ vem ligado e failover automático é obrigatório. O failover promove a réplica com menor atraso (tipicamente segundos). **A replicação é assíncrona e pode perder dados.**
- **Criptografia em trânsito**: definida na criação (Valkey 7.2+ / Redis 7+ permitem mudar depois); só em VPC; TLS mínimo 1.2 desde 28/04/2026.
- **Criptografia em repouso**: definida na criação; **se a chave CMK for apagada ou desativada, o cache fica irrecuperável**; rotação manual de chave não é suportada.

## 2. Recursos e ordem

1. `aws_elasticache_subnet_group` (`name`, `subnet_ids` privadas)
2. SG aceitando só da aplicação (`terraform-aws-security-groups`)
3. `aws_elasticache_replication_group`

## 3. Argumentos do replication group (provider)

| Argumento | Padrão | Regra |
|---|---|---|
| `replication_group_id`, `description` | — | obrigatórios |
| `engine` | `redis` | ou `valkey` |
| `num_cache_clusters` | 1 | **≥ 2** com failover ou Multi-AZ |
| `automatic_failover_enabled` | — | exigido por `multi_az_enabled` |
| `multi_az_enabled` | — | `true` (recomendação da AWS) |
| `at_rest_encryption_enabled` | false (redis), true (valkey) | `true` |
| `transit_encryption_enabled` | — | `true` (é o que liga a criptografia em trânsito) |
| `transit_encryption_mode` | — | `preferred` ou `required`; em grupo existente, aplique `preferred` primeiro e `required` depois |
| `subnet_group_name`, `security_group_ids` | — | rede privada |

Timeouts: criar 60 min, atualizar 40, apagar 45.

## 4. Código base: Valkey Multi-AZ com criptografia

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "private_subnet_ids" { type = list(string) }
variable "cache_security_group_id" { type = string }
variable "node_type" { type = string }

resource "aws_elasticache_subnet_group" "main" {
  name       = "app-cache"
  subnet_ids = var.private_subnet_ids
}

resource "aws_elasticache_replication_group" "main" {
  replication_group_id       = "app"
  description                = "Cache da aplicacao"
  engine                     = "valkey"
  node_type                  = var.node_type
  num_cache_clusters         = 2
  automatic_failover_enabled = true
  multi_az_enabled           = true
  subnet_group_name          = aws_elasticache_subnet_group.main.name
  security_group_ids         = [var.cache_security_group_id]
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  transit_encryption_mode    = "required"
}
```

Com criptografia em trânsito, o cliente precisa conectar por TLS. Autenticação: `auth_token_wo` ou `user_group_ids`.

## 5. Checklist

- [ ] Subnet group privado e SG restrito
- [ ] `num_cache_clusters >= 2`, failover automático e Multi-AZ
- [ ] Criptografia em trânsito e em repouso (decididas na criação)
- [ ] Chave KMS protegida (apagar a chave perde o cache)
