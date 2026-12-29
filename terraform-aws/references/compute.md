# Computação e Auto Scaling

Fonte: `r/instance`, `r/launch_template`, `r/autoscaling_group`, `r/autoscaling_policy` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). A página do ASG foi lida de forma integral só até cerca de 83% (39.872 de 48.207 caracteres); o restante veio por resumo: releia a página antes de depender de `instance_refresh` além de `min_healthy_percentage`, `warm_pool`, `traffic_source` e `timeouts`.

## aws_instance
- `ami` e `instance_type` são obrigatórios, a menos que `launch_template` os forneça. Opcionais principais: `subnet_id`, `vpc_security_group_ids`, `iam_instance_profile`, `user_data` / `user_data_base64`, `user_data_replace_on_change` (padrão false), `key_name`, `monitoring`, `associate_public_ip_address`, `disable_api_termination`, `tags`.
- `metadata_options`: `http_endpoint` (padrão enabled), `http_put_response_hop_limit` (padrão 1), `http_tokens` (`optional` ou `required`). `root_block_device`: `encrypted` padrão false; mudar `encrypted` ou `kms_key_id` exige substituição.
- Deprecado: `network_interface` (use `primary_network_interface`). `security_groups` é para EC2-Classic e VPC padrão: em VPC use `vpc_security_group_ids`.
- Não use `volume_tags` se as tags do volume são gerenciadas fora (ciclo de recriação). Mudanças em `ebs_block_device` em instância existente não são detectadas: use `aws_ebs_volume` + `aws_volume_attachment`, sem misturar.
- Alterar `instance_type` faz stop/start.

## aws_launch_template
- Todos os argumentos são opcionais. `name` é gerado se vazio; `name_prefix` conflita com `name`. `image_id` aceita `resolve:ssm:<parâmetro>`. **`user_data` deve estar em base64** (`filebase64(...)`).
- Padrões: `instance_initiated_shutdown_behavior` `stop`; `metadata_options.http_endpoint` `enabled`; `http_put_response_hop_limit` 1; `http_tokens` `optional`.
- Conflitos: `vpc_security_group_ids` com `network_interfaces.security_groups`; `instance_type` com `instance_requirements`; `default_version` com `update_default_version`.
- **`default_tags` do provider não se propagam para recursos criados pelo ASG**: use `tag_specifications` no template.
- Atributos: `id`, `arn`, `latest_version`.

## aws_autoscaling_group
- Obrigatórios: `max_size`, `min_size`, e um entre `launch_template`, `launch_configuration` ou `mixed_instances_policy`. Subnets em `vpc_zone_identifier`.
- `launch_template { id, version }`: `version` padrão `$Default`. Para disparar instance refresh por mudança do template use `aws_launch_template.x.latest_version`.
- Padrões: `health_check_grace_period` 300; `health_check_type` `"EC2"` ou `"ELB"`; `wait_for_capacity_timeout` "10m" (`"0"` pula a espera); `ignore_failed_scaling_activities` false; `max_instance_lifetime` 0 ou de 86400 a 31536000; `metrics_granularity` só `1Minute`.
- `instance_refresh { strategy = "Rolling", preferences { min_healthy_percentage, ... }, triggers }`: `checkpoint_delay` padrão 3600; `max_healthy_percentage` padrão 100 (100 a 200).
- `tag { key, value, propagate_at_launch }` com os três obrigatórios. **O ASG não recebe `default_tags` do provider.**
- `instance_maintenance_policy { min_healthy_percentage, max_healthy_percentage }` aparece no exemplo da doc.
- Existem `aws_autoscaling_attachment` e `aws_autoscaling_traffic_source_attachment`: não use a mesma fonte de tráfego em mais de um lugar (um `lifecycle` pode suprimir diferenças).
- Use `initial_lifecycle_hook` para hooks das instâncias iniciais, sem duplicar em `aws_autoscaling_lifecycle_hook`.

## aws_autoscaling_policy
- Obrigatórios: `name`, `autoscaling_group_name`. `policy_type`: `SimpleScaling`, `StepScaling`, `TargetTrackingScaling`, `PredictiveScaling` (a AWS usa SimpleScaling se omitido). **Omita `desired_capacity` do ASG anexado.**
- `target_tracking_configuration`: `target_value` obrigatório; `disable_scale_in` padrão false; métrica predefinida (`ASGAverageCPUUtilization`, `ASGAverageCPUUtilizationHighResolution`, `ASGAverageNetworkIn`, `ASGAverageNetworkOut`, `ALBRequestCountPerTarget`) ou customizada (as duas conflitam). `estimated_instance_warmup` configura o warmup.
- `cooldown` e `scaling_adjustment` só valem para SimpleScaling; `step_adjustment` só para StepScaling. `enabled` padrão true.
