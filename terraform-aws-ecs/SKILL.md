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

## 3. Código base: serviço Fargate atrás do ALB

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "region" { type = string }
variable "image" { type = string }
variable "private_subnet_ids" { type = list(string) }
variable "service_security_group_id" { type = string }
variable "target_group_arn" { type = string }

data "aws_caller_identity" "current" {}

data "aws_iam_policy_document" "assume_ecs" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [data.aws_caller_identity.current.account_id]
    }
  }
}

resource "aws_iam_role" "execution" {
  name               = "app-ecs-execution"
  assume_role_policy = data.aws_iam_policy_document.assume_ecs.json
}

resource "aws_iam_role_policy_attachment" "execution" {
  role       = aws_iam_role.execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_iam_role" "task" {
  name               = "app-ecs-task"
  assume_role_policy = data.aws_iam_policy_document.assume_ecs.json
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/app"
  retention_in_days = 30
}

resource "aws_ecs_cluster" "main" {
  name = "app"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_task_definition" "app" {
  family                   = "app"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "256"
  memory                   = "512"
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn

  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "X86_64"
  }

  container_definitions = jsonencode([
    {
      name         = "app"
      image        = var.image
      essential    = true
      portMappings = [{ containerPort = 8080 }]
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.app.name
          "awslogs-region"        = var.region
          "awslogs-stream-prefix" = "app"
        }
      }
    }
  ])
}

resource "aws_ecs_service" "app" {
  name            = "app"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = var.private_subnet_ids
    security_groups  = [var.service_security_group_id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.target_group_arn
    container_name   = "app"
    container_port   = 8080
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  lifecycle {
    ignore_changes = [desired_count]
  }

  depends_on = [aws_iam_role_policy_attachment.execution]
}

resource "aws_appautoscaling_target" "app" {
  min_capacity       = 2
  max_capacity       = 6
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.app.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "cpu-target"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.app.resource_id
  scalable_dimension = aws_appautoscaling_target.app.scalable_dimension
  service_namespace  = aws_appautoscaling_target.app.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value = 60

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

CPU, memória, porta e limites são de exemplo. O target group precisa de `target_type = "ip"`. O capacity provider (`FARGATE_SPOT`) é opcional e substitui `launch_type`.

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
