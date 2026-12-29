# Lambda, API Gateway, CloudFront, WAF, ElastiCache, SQS e SNS

Fonte: `r/<recurso>.html.markdown` em https://github.com/hashicorp/terraform-provider-aws/tree/main/website/docs (lido em 09/12/2026). A página `wafv2_web_acl` foi cortada em cerca de 40 mil caracteres e o resto veio por resumo (confiança menor): releia-a antes de depender das declarações de regra.

## Lambda
- **aws_lambda_function**: obrigatórios `function_name` e `role`. Código: exatamente um entre `filename`, `image_uri` e `s3_bucket`; `handler` e `runtime` obrigatórios em Zip. `package_type` padrão `Zip`. `memory_size` padrão 128 MB (128 a 32768). `timeout` padrão 3 s (até 1800 s em função comum; 5400 s só em invocações assíncronas e por event source em Lambda Managed Instances). `reserved_concurrent_executions` padrão -1 (0 desativa as invocações). `ephemeral_storage` 512 a 10240 MB. `vpc_config { subnet_ids, security_group_ids }`. `tracing_config.mode` `Active` ou `PassThrough`. `layers` até 5. Funções em VPC podem levar até 45 min para liberar ENIs ao apagar. Timeouts: 10 m.
- **aws_lambda_permission**: obrigatórios `action`, `function_name`, `principal`; opcionais `source_arn`, `source_account`, `qualifier`. Sem atributos.
- **aws_lambda_event_source_mapping**: `function_name` obrigatório; `event_source_arn` para Kinesis, DynamoDB, SQS, MQ, MSK. `batch_size` padrão 100 (streams) e **10 (SQS)**; `maximum_batching_window_in_seconds` 0 a 300; `scaling_config.maximum_concurrency` (SQS, mínimo 2); `starting_position` não vale para SQS.
- **aws_lambda_alias**: `name`, `function_name`, `function_version`; `routing_config.additional_version_weights`.

## API Gateway v2 (HTTP e WebSocket)
- `aws_apigatewayv2_api`: `name` (até 128), `protocol_type` (`HTTP` ou `WEBSOCKET`).
- `aws_apigatewayv2_stage`: `api_id`, `name`; `auto_deploy` padrão false; `access_log_settings { destination_arn, format }`.
- `aws_apigatewayv2_integration`: `integration_type` (`AWS`, `AWS_PROXY`, `HTTP`, `HTTP_PROXY`, `MOCK`); `payload_format_version` padrão `1.0`; `timeout` padrão 30 s (HTTP) e 29 s (WebSocket).
- `aws_apigatewayv2_route`: `api_id`, `route_key`; `target = "integrations/<id>"`; `authorization_type` padrão `NONE`.

## CloudFront
- **aws_cloudfront_distribution**: obrigatórios `default_cache_behavior`, `enabled`, `origin`, `restrictions`, `viewer_certificate`. A implantação leva cerca de 15 minutos. `viewer_protocol_policy`: `allow-all`, `https-only`, `redirect-to-https`. `price_class`: `PriceClass_All`, `_200`, `_100`. `http_version` padrão `http2`. `viewer_certificate.minimum_protocol_version` padrão **`TLSv1`**: declare um valor mais novo explicitamente. `web_acl_id` recebe o ARN de um WAFv2 de escopo `CLOUDFRONT` (criado em us-east-1).
- **aws_cloudfront_origin_access_control**: `origin_access_control_origin_type` (`s3`, `lambda`, `mediapackagev2`, `mediastore`), `signing_behavior` (`always`, `always-amz-auth`, `never`, `no-override`), `signing_protocol` (`sigv4`, `sigv4a`). Use `origin_access_control_id` na origem S3.

## WAFv2
- **aws_wafv2_web_acl**: obrigatórios `default_action`, `scope` (`CLOUDFRONT` ou `REGIONAL`; força recriação), `visibility_config` (os três campos obrigatórios). Blocos `rule` inline têm limitações conhecidas; ao usar `aws_wafv2_web_acl_rule`, aplique `lifecycle { ignore_changes = [rule] }`. `rate_based_statement` exige `limit`; `evaluation_window_sec` 60/120/300/600 (padrão 300).
- **aws_wafv2_web_acl_association**: `resource_arn` e `web_acl_arn`. **Não use para CloudFront**: use `web_acl_id` na distribuição.

## ElastiCache
- **aws_elasticache_replication_group**: obrigatórios `description` e `replication_group_id`. `engine`: `redis` (padrão) ou `valkey`. `num_cache_clusters` padrão 1 e **precisa ser ≥ 2 com `automatic_failover_enabled` ou `multi_az_enabled`**; `multi_az_enabled` exige `automatic_failover_enabled`. `at_rest_encryption_enabled` padrão false (redis) e true (valkey). `transit_encryption_enabled` liga a criptografia em trânsito; `transit_encryption_mode` aceita `preferred` e `required` (em grupo existente, nessa ordem). Timeouts: 60/40/45 m.
- **aws_elasticache_subnet_group**: `name`, `subnet_ids`.

## SQS e SNS
- **aws_sqs_queue** (todos opcionais): `visibility_timeout_seconds` 30 (0 a 43200); `message_retention_seconds` 345600 (60 a 1209600); `receive_wait_time_seconds` 0 (0 a 20); `delay_seconds` 0 (0 a 900); `max_message_size` 262144; `kms_data_key_reuse_period_seconds` 300. Uma política sem `Version "2012-10-17"` pode travar.
- **aws_sns_topic_subscription**: `topic_arn`, `protocol`, `endpoint`; `raw_message_delivery` padrão false; suporte total para `sqs`, `sms`, `lambda`, `firehose`, `application`; parcial para `email`, `email-json`, `http`, `https`.
