---
name: terraform-aws-ecs
description: Como construir Amazon ECS com Fargate usando Terraform do jeito certo - cluster, capacity providers, task definition com os papéis de execução e de tarefa, serviço em subnets privadas atrás de ALB (target type ip), circuit breaker, logs no CloudWatch e escala com Application Auto Scaling, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar cluster, task definition ou serviço ECS.
---

# ECS (Fargate) com Terraform

Fontes (lidas em 09/12/2026): ECS Developer Guide (`fargate-task-networking`, `task-iam-roles`, `task_execution_IAM_role`, `service-load-balancing`, `deployment-circuit-breaker`, `deployment-type-ecs`, `service-auto-scaling`, `service-autoscaling-targettracking`) e o provider (`r/ecs_cluster`, `r/ecs_cluster_capacity_providers`, `r/ecs_task_definition`, `r/ecs_service`, `r/appautoscaling_target`, `r/appautoscaling_policy`, `r/cloudwatch_log_group`). **A página "Amazon ECS best practices" veio vazia**: não há aqui regras da AWS sobre tamanho de tarefa nem logging. Imagens: `terraform-aws-ecr`.

## 1. Regras da documentação

- **Rede (Fargate)**: `network_mode = "awsvpc"`; cada tarefa tem a própria ENI; até 16 subnets e 5 SGs. Para puxar imagem, a tarefa precisa de **NAT** (subnet privada), IP público, ou **endpoints de interface do ECR**.
- **Load balancer**: Fargate usa **ALB ou NLB com target group `target_type = "ip"`** (Classic não). A AWS recomenda ALB salvo necessidade de NLB/GWLB.
- **Dois papéis diferentes**:
  - *Execution role* (`execution_role_arn`): o agente puxa a imagem, envia logs `awslogs`, lê segredos do Secrets Manager/SSM. Policy gerenciada `AmazonECSTaskExecutionRolePolicy`, trust em `ecs-tasks.amazonaws.com`.
  - *Task role* (`task_role_arn`): permissões do código. **Um role por task definition ou serviço, com o mínimo**; trust com `aws:SourceAccount` e `aws:SourceArn`. "Contêineres não são uma fronteira de segurança."
- **Deploy**: rolling update; `deployment_circuit_breaker { enable = true, rollback = true }` reverte para o último deploy COMPLETED (limite padrão: 50% limitado entre 3 e 200 tarefas). O scheduler precisa conseguir parar ou iniciar ao menos uma tarefa, ou o deploy trava.
- **Escala**: Application Auto Scaling (target tracking, step, agendada, preditiva). ECS publica CPU e memória a cada minuto; a escala parte das tarefas **em execução**; scale-in fica desligado durante deploys; não edite os alarmes gerenciados.

## 2. Recursos e ordem

1. `aws_cloudwatch_log_group` (com `retention_in_days`)
2. `aws_iam_role` de execução (+ `AmazonECSTaskExecutionRolePolicy`) e de tarefa
3. `aws_ecs_cluster` (+ `setting { name = "containerInsights" ... }`) e `aws_ecs_cluster_capacity_providers` (`FARGATE`, `FARGATE_SPOT`)
4. `aws_ecs_task_definition` (Fargate: `cpu` e `memory` **obrigatórios**)
5. `aws_lb_target_group` com `target_type = "ip"` + listener (`terraform-aws-alb`)
6. `aws_ecs_service` (subnets privadas, SG, `load_balancer`, circuit breaker)
7. `aws_appautoscaling_target` + `aws_appautoscaling_policy`

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_ecs_cluster" "foo" {
  name = "white-hart"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_cluster_capacity_providers" "example" {
  cluster_name = aws_ecs_cluster.example.name

  capacity_providers = ["FARGATE"]

  default_capacity_provider_strategy {
    base              = 1
    weight            = 100
    capacity_provider = "FARGATE"
  }
}

resource "aws_appautoscaling_target" "ecs_target" {
  max_capacity       = 4
  min_capacity       = 1
  resource_id        = "service/${aws_ecs_cluster.example.name}/${aws_ecs_service.example.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}
```

A task definition de exemplo da doc é Fargate com Windows (`operating_system_family = "WINDOWS_SERVER_2019_CORE"`, `cpu_architecture = "X86_64"` ou `ARM64`); o valor de `operating_system_family` para Linux não estava no trecho lido: confira na página `r/ecs_task_definition` antes de escrever. `container_definitions` é JSON (aspas internas com escape). O exemplo de `aws_ecs_service` da doc usa EC2 com `iam_role` e `ordered_placement_strategy`, que **não se aplicam a Fargate**: para Fargate declare `launch_type = "FARGATE"` (ou `capacity_provider_strategy`), `network_configuration { subnets, security_groups, assign_public_ip = false }` e `load_balancer { target_group_arn, container_name, container_port }`.

## 4. Armadilhas do provider

- `aws_ecs_service`: `desired_count` padrão **0**; `launch_type` padrão **EC2** (conflita com `capacity_provider_strategy`); `health_check_grace_period_seconds` só com LB; serviço pode travar em `DRAINING` sem `depends_on` da policy do IAM relacionada.
- `aws_appautoscaling_policy`: `policy_type` padrão **StepScaling**: declare `TargetTrackingScaling`. `ALBRequestCountPerTarget` exige `resource_label` e não funciona com blue/green.
- `aws_cloudwatch_log_group`: `retention_in_days = 0` nunca expira.
- EFS em tarefa: `transit_encryption` padrão `DISABLED`.

## 5. Checklist

- [ ] Subnets privadas + NAT ou endpoints do ECR
- [ ] Execution role e task role separados, mínimos
- [ ] Target group `ip` atrás do ALB, tarefas aceitando só do SG do ALB
- [ ] Circuit breaker com rollback
- [ ] Log group com retenção definida
- [ ] Application Auto Scaling com `TargetTrackingScaling`
- [ ] Imagens no ECR com scan (`terraform-aws-ecr`)
