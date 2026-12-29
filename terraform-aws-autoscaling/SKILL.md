---
name: terraform-aws-autoscaling
description: Como construir EC2 Auto Scaling com Terraform do jeito certo - launch template versionado, Auto Scaling Group em várias AZs, health check do ELB, warmup, política de target tracking, escala agendada e instance refresh, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um Auto Scaling Group, launch template ou política de escala de instâncias.
---

# Auto Scaling com Terraform

Fontes (lidas em 09/12/2026): EC2 Auto Scaling User Guide (`launch-templates`, `as-scaling-target-tracking`, `ec2-auto-scaling-default-instance-warmup`, `ec2-auto-scaling-scaling-cooldowns`, `ec2-auto-scaling-health-checks`, `health-check-grace-period`, `asg-capacity-limits`, `auto-scaling-benefits`, `asg-instance-refresh`, `ec2-auto-scaling-scheduled-scaling`, `as-scaling-simple-step`) e o provider (`r/launch_template`, `r/autoscaling_group`, `r/autoscaling_policy`, `r/autoscaling_schedule`). A página "Auto Scaling best practices" veio vazia. A página do ASG no provider foi lida integralmente só até ~83%.

## 1. Regras da documentação

- **Launch template** em vez de launch configuration (recomendação da AWS); templates têm versões.
- **Várias AZs**: subnets de AZs diferentes em `vpc_zone_identifier`; o grupo distribui por igual e rebalanceia.
- **Health check do ELB** quando há load balancer (`health_check_type = "ELB"`); instância não saudável é substituída.
- **Target tracking** (ou step) em vez de simple scaling e cooldown: a AWS diz para não usar simple scaling.
- **Default instance warmup**: não vem ligado; a AWS "recomenda fortemente" configurar; se não souber, comece com **300 s**.
- **Métricas de 1 minuto**: para métricas de EC2 no target tracking, ligue o monitoramento detalhado.
- `desired_capacity` entre mínimo e máximo; **com políticas de escala, omita `desired_capacity`** no ASG (nota do provider).
- **Não edite os alarmes** que o target tracking cria.

## 2. Recursos e ordem

1. `aws_launch_template` (AMI, tipo, SG, instance profile, `user_data` em base64, `tag_specifications`)
2. `aws_autoscaling_group` (subnets privadas em 2+ AZs, `launch_template`, `min_size`, `max_size`, `health_check_type`, `target_group_arns` do ALB)
3. `aws_autoscaling_policy` (target tracking)
4. Opcional: `aws_autoscaling_schedule`

## 3. Código base: launch template, ASG e target tracking

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "private_subnet_ids" { type = list(string) }
variable "security_group_ids" { type = list(string) }
variable "target_group_arn" { type = string }
variable "instance_profile_name" { type = string }
variable "ami_id" { type = string }

resource "aws_launch_template" "app" {
  name_prefix            = "app-"
  image_id               = var.ami_id
  instance_type          = "t3.micro"
  vpc_security_group_ids = var.security_group_ids

  iam_instance_profile {
    name = var.instance_profile_name
  }

  metadata_options {
    http_tokens = "required"
  }

  monitoring {
    enabled = true
  }

  tag_specifications {
    resource_type = "instance"
    tags          = { Name = "app" }
  }
}

resource "aws_autoscaling_group" "app" {
  name_prefix             = "app-"
  min_size                = 2
  max_size                = 6
  vpc_zone_identifier     = var.private_subnet_ids
  target_group_arns       = [var.target_group_arn]
  health_check_type       = "ELB"
  default_instance_warmup = 300

  launch_template {
    id      = aws_launch_template.app.id
    version = aws_launch_template.app.latest_version
  }

  instance_refresh {
    strategy = "Rolling"

    preferences {
      min_healthy_percentage = 90
    }
  }

  tag {
    key                 = "Name"
    value               = "app"
    propagate_at_launch = true
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-target"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }

    target_value = 50
  }
}
```

Tamanhos, tipo e alvo de CPU são de exemplo: combine com o usuário. Não há `desired_capacity` porque a política controla o tamanho.

## 4. Detalhes que importam

- **Métricas de target tracking**: `ASGAverageCPUUtilization`, `ASGAverageCPUUtilizationHighResolution`, `ASGAverageNetworkIn`, `ASGAverageNetworkOut`, `ALBRequestCountPerTarget` (exige o rótulo do target group). Não funcionam: RequestCount e Latency do ALB. Valor alvo: o mais alto possível com folga para picos (a doc não dá um número).
- **Grace period**: padrão 300 no provider (0 via CLI); alto demais reduz a eficácia do health check.
- **Instance refresh**: com `version = "$Latest"` o refresh não dispara (resumo da doc do provider): use `latest_version`. Padrões da AWS: mínimo saudável 90%, checkpoint delay 3600 s, rollback desligado.
- **Tags**: o ASG **não recebe `default_tags`** do provider; use `tag { ... propagate_at_launch = true }` e `tag_specifications` no launch template.
- **Escala agendada**: cron de 5 campos, UTC por padrão, até 125 ações por grupo; `aws_autoscaling_schedule` com `-1` para não mudar um valor.
- Durante rebalanceamento o grupo pode passar do máximo em 10% ou 1 instância.

## 5. Spot, hooks e manutenção

Fontes (lidas em 28/12/2026): provider `r/autoscaling_group`, `r/autoscaling_lifecycle_hook`, `r/autoscaling_policy`; EC2 Auto Scaling `termination-policies` e `instance-protection`.

Instâncias mistas: trocam o bloco `launch_template` por `mixed_instances_policy`.

```hcl
variable "private_subnet_ids" { type = list(string) }
variable "launch_template_id" { type = string }

resource "aws_autoscaling_group" "mixed" {
  name_prefix         = "mixed-"
  min_size            = 2
  max_size            = 10
  vpc_zone_identifier = var.private_subnet_ids
  capacity_rebalance  = true

  mixed_instances_policy {
    instances_distribution {
      on_demand_base_capacity                  = 2
      on_demand_percentage_above_base_capacity = 25
      spot_allocation_strategy                 = "price-capacity-optimized"
    }

    launch_template {
      launch_template_specification {
        launch_template_id = var.launch_template_id
        version            = "$Latest"
      }

      override {
        instance_type = "t3.medium"
      }

      override {
        instance_type = "t3a.medium"
      }
    }
  }

  instance_maintenance_policy {
    min_healthy_percentage = 90
    max_healthy_percentage = 120
  }
}

resource "aws_autoscaling_lifecycle_hook" "drain" {
  name                   = "drain"
  autoscaling_group_name = aws_autoscaling_group.mixed.name
  lifecycle_transition   = "autoscaling:EC2_INSTANCE_TERMINATING"
  default_result         = "CONTINUE"
  heartbeat_timeout      = 300
}
```

Com `version = "$Latest"` o instance refresh não dispara sozinho; se precisar dele, referencie `latest_version` do template.

## 6. Outros controles

- **Escala preditiva**: `policy_type = "PredictiveScaling"`; o `mode` padrão é `ForecastOnly` (só prevê). Use `ForecastAndScale` depois de conferir a previsão.
- **Warm pool**: bloco `warm_pool` (`pool_state` padrão `Stopped`, `min_size`, `max_group_prepared_capacity`) para apps que demoram a subir.
- **Scale-in**: `termination_policies` e `protect_from_scale_in`. A proteção não impede substituição por health check nem interrupção Spot.
- Hook que precisa valer já nas primeiras instâncias vai em `initial_lifecycle_hook` no ASG.

## 7. Checklist

- [ ] Launch template versionado + `latest_version` no ASG
- [ ] Subnets privadas em 2+ AZs
- [ ] `health_check_type = "ELB"` com target group do ALB
- [ ] Target tracking + default instance warmup configurado
- [ ] Monitoramento detalhado ligado (o launch template tem bloco `monitoring { enabled = true }` no exemplo da doc)
- [ ] Sem `desired_capacity` quando há política
- [ ] Tags propagadas manualmente (sem `default_tags`)
