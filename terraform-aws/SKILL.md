---
name: terraform-aws
description: Referência dos recursos do provider hashicorp/aws para Terraform - configuração e autenticação do provider, default_tags e, com argumentos, padrões e avisos da documentação, VPC, subnets, NAT, security groups, EC2, launch template, Auto Scaling, load balancer, RDS, Aurora, S3, Route 53, ACM, IAM, KMS, CloudWatch, SNS, SQS, ECS, ECR, EKS, Lambda, API Gateway, CloudFront, WAF, ElastiCache, RDS Proxy, VPC endpoints, CloudTrail, Config, GuardDuty e Backup. Use quando a tarefa escrever ou revisar Terraform para a AWS e precisar dos argumentos exatos de um recurso; para construir um serviço use a skill terraform-aws-<serviço> e, para projetar uma infra completa, /devops aws.
---

# Terraform na AWS: referência de recursos

> Esta skill é a **referência de recursos**. Para projetar e montar uma infraestrutura completa que escala, use `/devops aws ...` (`devops-aws`), que consulta esta referência.

Fonte: documentação do provider em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (arquivos `index.html.markdown` e `r/<recurso>.html.markdown`; a página do Terraform Registry não renderiza sem JavaScript). Lida em 09/12/2026; a página do provider não informa o número da versão mais recente e usa `~> 6.0` nos exemplos. Não use argumento que não esteja nas referências: em dúvida, leia o arquivo do recurso.

## Provider e autenticação

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

- **A região precisa estar definida** (parâmetro, `AWS_REGION`/`AWS_DEFAULT_REGION` ou config compartilhado). Quase todo recurso regional aceita `region` para sobrescrever.
- Precedência das credenciais (maior para menor): parâmetros do provider → variáveis de ambiente → arquivo de credenciais compartilhado → arquivo de config → credenciais de container (CodeBuild, ECS, EKS IRSA) → instance profile (EC2).
- **Credenciais fixas no código não são recomendadas** (risco de vazar). Use perfil (`AWS_PROFILE`), SSO, OIDC ou role.
- `assume_role { role_arn, session_name, external_id, ... }`; a página diz que variáveis de ambiente **não** servem para assumir role.
- `default_tags`: tags do recurso com a mesma chave sobrescrevem as do provider. **`aws_autoscaling_group` não recebe `default_tags`.**
- `allowed_account_ids` / `forbidden_account_ids` (mutuamente exclusivos): evitam aplicar na conta errada.
- Deprecado: `s3_us_east_1_regional_endpoint` (removido na v7.0.0).

## Skills de construção por serviço

Para **construir** um serviço (ordem, código base, regras e checklist), use a skill dele: `terraform-aws-vpc`, `terraform-aws-security-groups`, `terraform-aws-ec2`, `terraform-aws-autoscaling`, `terraform-aws-alb`, `terraform-aws-ecs`, `terraform-aws-ecr`, `terraform-aws-eks`, `terraform-aws-s3`, `terraform-aws-rds`, `terraform-aws-aurora`, `terraform-aws-elasticache`, `terraform-aws-iam`, `terraform-aws-route53-acm`, `terraform-aws-cloudwatch`, `terraform-aws-lambda`, `terraform-aws-cloudfront`, `terraform-aws-sqs-sns`, `terraform-aws-governance`. Esta skill guarda a configuração do provider e a lista completa de argumentos.

## Onde achar cada recurso

| Assunto | Recursos | Referência |
|---|---|---|
| Rede | `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_nat_gateway`, `aws_eip`, `aws_route_table`, `aws_route_table_association`, `aws_security_group`, `aws_vpc_security_group_ingress_rule`, `aws_vpc_security_group_egress_rule` | `references/network.md` |
| Computação e escala | `aws_instance`, `aws_launch_template`, `aws_autoscaling_group`, `aws_autoscaling_policy` | `references/compute.md` |
| Load balancer | `aws_lb`, `aws_lb_target_group`, `aws_lb_listener` | `references/load-balancer.md` |
| Banco | `aws_db_instance`, `aws_db_subnet_group`, `aws_db_parameter_group` | `references/database.md` |
| Armazenamento, DNS, IAM, alarmes | `aws_s3_bucket*`, `aws_route53_*`, `aws_acm_*`, `aws_iam_*`, `aws_kms_key`, `aws_secretsmanager_secret`, `aws_cloudwatch_metric_alarm`, `aws_sns_topic` | `references/storage-dns-iam.md` |
| Containers e escala de serviço | `aws_ecs_*`, `aws_ecr_*`, `aws_eks_*`, `aws_appautoscaling_*`, `aws_cloudwatch_log_group` | `references/containers.md` |
| Lambda, API, borda, cache, filas | `aws_lambda_*`, `aws_apigatewayv2_*`, `aws_cloudfront_*`, `aws_wafv2_*`, `aws_elasticache_*`, `aws_sqs_queue`, `aws_sns_topic_subscription` | `references/serverless-edge-messaging.md` |
| Rede e operação extras | `aws_vpc_endpoint`, `aws_flow_log`, `aws_network_acl*`, `aws_ebs_volume`, `aws_ssm_parameter`, `aws_db_proxy*`, `aws_rds_cluster*`, `aws_autoscaling_schedule` | `references/network-ops-extras.md` |
| Governança | `aws_cloudtrail`, `aws_config_*`, `aws_guardduty_detector`, `aws_backup_*`, `aws_organizations_*`, `aws_securityhub_account` | `references/governance.md` |
| State remoto | backend `s3` com `use_lockfile` | `terraform-state-backends` e `devops-aws/references/estrutura-aws.md` |

## Avisos que a documentação do provider destaca

- **Security group**: não use `ingress`/`egress` inline junto com `aws_vpc_security_group_*_rule` ou `aws_security_group_rule`. A página recomenda os recursos de regra separados (uma regra por recurso).
- **Route table**: `route` inline não combina com `aws_route`. A API aceita NAT ID em `gateway_id` e causa diff permanente: use `nat_gateway_id`.
- **RDS**: usuário e senha ficam em **texto puro no state**; use `manage_master_user_password` ou `password_wo`.
- **S3**: os argumentos inline de `aws_s3_bucket` (`acl`, `versioning`, `lifecycle_rule`, `server_side_encryption_configuration` etc.) estão deprecados: use os recursos separados.
- **IAM role**: `inline_policy` e `managed_policy_arns` estão deprecados.
- **`aws_instance`**: `network_interface` está deprecado (use `primary_network_interface`); em VPC use `vpc_security_group_ids`, não `security_groups`.

## Ajustes do provider

Fonte (lida em 28/12/2026): `index.html.markdown` e `guides/version-6-upgrade.html.markdown` do provider.

- `ignore_tags { keys = [...] key_prefixes = [...] }`: evita diff eterno em tags criadas por fora (EKS, ferramentas de governança).
- `region` no recurso (v6): gerencia em outra região sem provider com `alias`.
- Throttling: `max_retries` (padrão 25) e `retry_mode` (`standard` ou `adaptive`).
- `endpoints {}`, `use_fips_endpoint`, `use_dualstack_endpoint`: LocalStack, endpoints privados e FIPS.
- CI com OIDC: `assume_role_with_web_identity`.

## Mudanças da v6 que quebram código antigo

- `aws_eip`: `vpc` saiu, use `domain = "vpc"`.
- `aws_eks_addon`: use `resolve_conflicts_on_create` e `resolve_conflicts_on_update`.
- `aws_instance`: `user_data` fica em texto puro no state (nunca ponha segredo); `cpu_core_count` e `cpu_threads_per_core` viraram `cpu_options`.
- `data "aws_ami"` com `most_recent = true` exige `owners` ou filtro por `image-id` ou `owner-id`.
- `aws_api_gateway_deployment`: `stage_name` e `canary_settings` foram para `aws_api_gateway_stage`.

## Sem referência nestas skills

DynamoDB, EFS, SSM, Secrets Manager (só o básico em `terraform-aws-iam`), Step Functions e EventBridge. Para eles, leia a página do recurso no provider antes de escrever.
