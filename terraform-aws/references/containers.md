# Containers: ECS, ECR, EKS e Application Auto Scaling

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). Decisões de arquitetura: `devops-aws/references/containers.md`.

## aws_ecs_cluster e aws_ecs_cluster_capacity_providers
- `aws_ecs_cluster`: `name` obrigatório (até 255 letras, números, hífens, underscores). `setting { name = "containerInsights", value = "enabled" }` (valores `enhanced`, `enabled`, `disabled`). `configuration.execute_command_configuration` (`logging`: `NONE`, `DEFAULT`, `OVERRIDE`; com `OVERRIDE`, `log_configuration` é obrigatório; a criptografia fica desligada se não for especificada).
- `aws_ecs_cluster_capacity_providers`: `cluster_name`, `capacity_providers` (aceita `FARGATE` e `FARGATE_SPOT`), `default_capacity_provider_strategy { capacity_provider, base (padrão 0), weight (padrão 0) }`; só um provider pode definir `base`. Ao substituir um `aws_ecs_capacity_provider` associado, use `replace_triggered_by`.

```hcl
resource "aws_ecs_cluster_capacity_providers" "example" {
  cluster_name = aws_ecs_cluster.example.name

  capacity_providers = ["FARGATE"]

  default_capacity_provider_strategy {
    base              = 1
    weight            = 100
    capacity_provider = "FARGATE"
  }
}
```

## aws_ecs_task_definition
- Obrigatórios: `family`, `container_definitions` (JSON; aspas dentro do JSON precisam de escape).
- Fargate: `requires_compatibilities = ["FARGATE"]`, `network_mode = "awsvpc"`, `cpu` e `memory` **obrigatórios**, `runtime_platform` com `operating_system_family`.
- `network_mode`: `awsvpc`, `bridge`, `host`, `none`. `execution_role_arn` (agente puxa imagem, logs, secrets) e `task_role_arn` (código da aplicação) são **papéis diferentes**.
- `ephemeral_storage.size_in_gib`: 21 a 200. EFS: `transit_encryption` padrão `DISABLED`; autorização IAM exige criptografia em trânsito.
- `skip_destroy` padrão false; `track_latest` padrão false.

```hcl
resource "aws_ecs_task_definition" "test" {
  family                   = "test"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 1024
  memory                   = 2048
  container_definitions    = <<TASK_DEFINITION
[
  {
    "name": "iis",
    "image": "mcr.microsoft.com/windows/servercore/iis",
    "cpu": 1024,
    "memory": 2048,
    "essential": true
  }
]
TASK_DEFINITION

  runtime_platform {
    operating_system_family = "WINDOWS_SERVER_2019_CORE"
    cpu_architecture        = "X86_64"
  }
}
```

## aws_ecs_service
- Obrigatório: `name`. Padrões: `desired_count` **0**; `launch_type` `EC2` (conflita com `capacity_provider_strategy`); `scheduling_strategy` `REPLICA` (Fargate não usa `DAEMON`); `deployment_controller.type` `ECS`; `deployment_configuration.strategy` `ROLLING` (também `BLUE_GREEN`, `LINEAR`, `CANARY`); `wait_for_steady_state` false; `platform_version` `LATEST` (Fargate).
- `network_configuration`: `subnets` obrigatório; `assign_public_ip` padrão false (Fargate); `security_groups` (usa o SG padrão do VPC se omitido).
- `load_balancer { target_group_arn, container_name, container_port }`; **Fargate só aceita ALB e NLB, com target type `ip`**. `health_check_grace_period_seconds` só para serviços com LB.
- `deployment_circuit_breaker { enable, rollback }` (os dois obrigatórios). `deployment_maximum_percent` e `deployment_minimum_healthy_percent`: sem padrão documentado.
- Aviso: um serviço em `DRAINING` pode travar se faltar `depends_on` para o `aws_iam_role_policy` relacionado. Timeouts: 20 m.
- A página do recurso não diz como combinar `desired_count` com Application Auto Scaling; a doc de service auto scaling da AWS afirma que o escalonamento parte do número real de tarefas em execução, não do `desired_count`.

## aws_ecr_repository e aws_ecr_lifecycle_policy
- `aws_ecr_repository`: `name`; `image_tag_mutability` padrão `MUTABLE` (também `IMMUTABLE`, `IMMUTABLE_WITH_EXCLUSION`, `MUTABLE_WITH_EXCLUSION`); `image_scanning_configuration { scan_on_push }` (**por padrão o scan é manual**); `encryption_configuration` (`AES256` padrão, `KMS`, `KMS_DSSE`); `force_delete` padrão false.
- `aws_ecr_lifecycle_policy`: `repository` e `policy` (JSON). **Só uma por repositório**; a API reordena por `rulePriority`, então regras fora de ordem causam recriação a cada plan. A doc recomenda o data source `aws_ecr_lifecycle_policy_document`.

## aws_eks_cluster, node group, acesso e add-ons
- `aws_eks_cluster`: `name` (1 a 100 caracteres), `role_arn`, `vpc_config { subnet_ids }` (ao menos **2 AZs**). `endpoint_private_access` padrão false, `endpoint_public_access` padrão true, `public_access_cidrs` (EKS usa `0.0.0.0/0` se omitido). `access_config.authentication_mode`: `CONFIG_MAP`, `API`, `API_AND_CONFIG_MAP`. `deletion_protection` padrão false. `encryption_config` (`provider.key_arn`, `resources = ["secrets"]`). `version`: sem downgrade; usa a mais recente na criação se omitido. Auto Mode: `compute_config.enabled`, `kubernetes_network_config.elastic_load_balancing.enabled` e `storage_config.block_storage.enabled` devem ser todos true (ou todos false) e `bootstrap_self_managed_addons = false`. Timeouts: criar 30 m, atualizar 60 m, apagar 15 m. Use `depends_on` do attachment da policy do role do cluster.
- `aws_eks_node_group`: `cluster_name`, `node_role_arn`, `subnet_ids`, `scaling_config { desired_size, max_size, min_size }`. `instance_types` padrão `["t3.medium"]`; `capacity_type` `ON_DEMAND` ou `SPOT`; `update_config { max_unavailable }`; `node_repair_config.enabled` padrão false. Use `depends_on` das policies do role dos nós. Timeouts: 60 m.
- `aws_eks_access_entry`: `cluster_name`, `principal_arn`, `type` padrão `STANDARD`. `aws_eks_access_policy_association`: `policy_arn` (ex.: `arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy`), `access_scope { type = "namespace" | "cluster" }`.
- `aws_eks_addon`: `addon_name`, `cluster_name`; `resolve_conflicts_on_create` (`NONE`, `OVERWRITE`), `resolve_conflicts_on_update` (`NONE`, `OVERWRITE`, `PRESERVE`).

## aws_appautoscaling_target e aws_appautoscaling_policy (ECS e outros)
- `aws_appautoscaling_target`: `max_capacity`, `min_capacity`, `resource_id` (ECS: `service/<cluster>/<serviço>`), `scalable_dimension` (`ecs:service:DesiredCount`), `service_namespace` (`ecs`).
- `aws_appautoscaling_policy`: `policy_type` padrão **`StepScaling`** (também `TargetTrackingScaling`, `PredictiveScaling`). `target_tracking_scaling_policy_configuration { target_value, predefined_metric_specification { predefined_metric_type }, scale_in_cooldown, scale_out_cooldown, disable_scale_in (padrão false) }`; `resource_label` obrigatório para `ALBRequestCountPerTarget`. A página do provider não lista os valores de `predefined_metric_type`.

## aws_cloudwatch_log_group
`retention_in_days` aceita 1, 3, 5, 7, 14, 30, 60, 90, 120, 150, 180, 365, 400, 545, 731, 1096, 1827, 2192, 2557, 2922, 3288, 3653 ou 0 (nunca expira); `kms_key_id`; `deletion_protection_enabled` padrão false; `log_group_class` (`STANDARD`, `INFREQUENT_ACCESS`, `DELIVERY`).
