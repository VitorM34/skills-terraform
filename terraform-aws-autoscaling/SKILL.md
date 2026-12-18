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

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_launch_template" "example" {
  name_prefix   = "example"
  image_id      = "ami-1a2b3c"
  instance_type = "t2.micro"
}

resource "aws_autoscaling_group" "example" {
  availability_zones = ["us-east-1a"]
  desired_capacity   = 1
  max_size           = 2
  min_size           = 1

  launch_template {
    id      = aws_launch_template.example.id
    version = aws_launch_template.example.latest_version
  }

  tag {
    key                 = "Key"
    value               = "Value"
    propagate_at_launch = true
  }

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
    triggers = ["tag"]
  }
}

resource "aws_autoscaling_policy" "example" {
  # ... other configuration ...

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }

    target_value = 40.0
  }
}
```

Os exemplos da doc usam `availability_zones`; em VPC, use `vpc_zone_identifier = [ids das subnets privadas]` (argumento do provider). `target_value = 40.0`, AMI e tipos são valores de exemplo. Para o ASG, a política precisa de `name`, `autoscaling_group_name` e `policy_type = "TargetTrackingScaling"`.

## 4. Detalhes que importam

- **Métricas de target tracking**: `ASGAverageCPUUtilization`, `ASGAverageNetworkIn`, `ASGAverageNetworkOut`, `ALBRequestCountPerTarget` (exige o rótulo do target group). Não funcionam: RequestCount e Latency do ALB. Valor alvo: o mais alto possível com folga para picos (a doc não dá um número).
- **Grace period**: padrão 300 no provider (0 via CLI); alto demais reduz a eficácia do health check.
- **Instance refresh**: com `version = "$Latest"` o refresh não dispara (resumo da doc do provider): use `latest_version`. Padrões da AWS: mínimo saudável 90%, checkpoint delay 3600 s, rollback desligado.
- **Tags**: o ASG **não recebe `default_tags`** do provider; use `tag { ... propagate_at_launch = true }` e `tag_specifications` no launch template.
- **Escala agendada**: cron de 5 campos, UTC por padrão, até 125 ações por grupo; `aws_autoscaling_schedule` com `-1` para não mudar um valor.
- Durante rebalanceamento o grupo pode passar do máximo em 10% ou 1 instância.

## 5. Checklist

- [ ] Launch template versionado + `latest_version` no ASG
- [ ] Subnets privadas em 2+ AZs
- [ ] `health_check_type = "ELB"` com target group do ALB
- [ ] Target tracking + default instance warmup configurado
- [ ] Monitoramento detalhado ligado (o launch template tem bloco `monitoring { enabled = true }` no exemplo da doc)
- [ ] Sem `desired_capacity` quando há política
- [ ] Tags propagadas manualmente (sem `default_tags`)
