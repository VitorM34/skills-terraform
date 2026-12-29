---
name: terraform-aws-lambda
description: Como construir funções AWS Lambda com Terraform do jeito certo - função com execution role mínimo, memória e timeout, VPC, concorrência, permissões de invocação, gatilho de SQS e API Gateway HTTP, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar uma função Lambda ou uma API HTTP na AWS.
---

# Lambda (e API Gateway HTTP) com Terraform

Fontes (lidas em 09/12/2026): Lambda Developer Guide (`best-practices`, `configuration-vpc`, `lambda-concurrency`, `lambda-intro-execution-role`) e o provider (`r/lambda_function`, `r/lambda_permission`, `r/lambda_event_source_mapping`, `r/lambda_alias`, `r/apigatewayv2_api`, `r/apigatewayv2_stage`, `r/apigatewayv2_integration`, `r/apigatewayv2_route`).

## 1. Regras da documentação

- **Execution role**: trust em `lambda.amazonaws.com`; a policy básica do console é `AWSLambdaBasicExecutionRole`; use o IAM Access Analyzer para o mínimo. Em VPC: `AWSLambdaVPCAccessExecutionRole` (ou as permissões de ENI).
- **Código**: reutilize o ambiente de execução; seja idempotente; evite recursão (concorrência reservada 0 interrompe); ajuste a memória pela memória usada.
- **SQS**: o timeout da função **não pode passar o visibility timeout da fila** (a criação falha; a atualização pode duplicar mensagens). Batch até 6 MB, janela até 5 min, use resposta parcial de batch.
- **Concorrência**: 1.000 por região na conta (900 reserváveis); escala 1.000 ambientes a cada 10 s por função; provisionada tem custo.
- **VPC**: ENIs Hyperplane; remover ENIs pode levar até 20 min (o provider diz até 45 min para apagar); IPv6 exige subnets dual-stack.

## 2. Argumentos do provider

- `aws_lambda_function`: `function_name`, `role`; um entre `filename`, `image_uri`, `s3_bucket`; `handler` e `runtime` em Zip. Padrões: `memory_size` 128 MB (até 32.768), `timeout` **3 s** (função comum vai até **1800 s**; 5400 s vale só para invocações assíncronas e por event source em Lambda Managed Instances), `reserved_concurrent_executions` -1, `package_type` Zip. `vpc_config { subnet_ids, security_group_ids }`, `tracing_config.mode`, `logging_config`, até 5 `layers`.
- `aws_lambda_permission`: `action`, `function_name`, `principal`, `source_arn` (restrinja ao recurso que invoca).
- `aws_lambda_event_source_mapping`: `function_name`, `event_source_arn`; `batch_size` padrão 10 para SQS; `scaling_config.maximum_concurrency` (SQS, mínimo 2).
- `aws_lambda_alias`: `name`, `function_name`, `function_version`; `routing_config` para pesos entre versões.
- API HTTP: `aws_apigatewayv2_api` (`protocol_type = "HTTP"`), `aws_apigatewayv2_integration` (`AWS_PROXY`; `payload_format_version` padrão `1.0`; timeout 30 s), `aws_apigatewayv2_route` (`route_key`, `target = "integrations/<id>"`, `authorization_type` padrão `NONE`), `aws_apigatewayv2_stage` (`auto_deploy` padrão false; `access_log_settings`).

## 3. Ordem

1. `aws_iam_role` + policies (`terraform-aws-iam`); `aws_cloudwatch_log_group`
2. `aws_lambda_function` (+ `aws_lambda_alias` se usar versões)
3. Gatilho: `aws_lambda_event_source_mapping` (SQS) ou API (`aws_apigatewayv2_*`) + `aws_lambda_permission` com `source_arn`

## 4. Código base: função com SQS e API HTTP

Montado a partir dos argumentos da documentação do provider (conferidos em 28/12/2026). Passa no `terraform fmt`; **ainda não passou no `terraform validate`**. As `variable` são o que vem de outras partes da infra.

```hcl

variable "package_path" { type = string }
variable "runtime" { type = string }
variable "handler" { type = string }
variable "queue_arn" { type = string }

data "aws_iam_policy_document" "assume_lambda" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "lambda" {
  name               = "app-lambda"
  assume_role_policy = data.aws_iam_policy_document.assume_lambda.json
}

resource "aws_iam_role_policy_attachment" "lambda" {
  for_each = toset([
    "AWSLambdaBasicExecutionRole",
    "AWSLambdaSQSQueueExecutionRole",
  ])

  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/${each.key}"
}

resource "aws_cloudwatch_log_group" "lambda" {
  name              = "/aws/lambda/app"
  retention_in_days = 30
}

resource "aws_lambda_function" "app" {
  function_name    = "app"
  role             = aws_iam_role.lambda.arn
  filename         = var.package_path
  source_code_hash = filebase64sha256(var.package_path)
  runtime          = var.runtime
  handler          = var.handler
  memory_size      = 256
  timeout          = 15

  logging_config {
    log_format = "JSON"
    log_group  = aws_cloudwatch_log_group.lambda.name
  }

  depends_on = [aws_iam_role_policy_attachment.lambda]
}

resource "aws_lambda_event_source_mapping" "sqs" {
  function_name           = aws_lambda_function.app.arn
  event_source_arn        = var.queue_arn
  batch_size              = 10
  function_response_types = ["ReportBatchItemFailures"]

  scaling_config {
    maximum_concurrency = 5
  }
}

resource "aws_apigatewayv2_api" "app" {
  name          = "app"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "app" {
  api_id                 = aws_apigatewayv2_api.app.id
  integration_type       = "AWS_PROXY"
  integration_uri        = aws_lambda_function.app.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_route" "app" {
  api_id             = aws_apigatewayv2_api.app.id
  route_key          = "GET /"
  target             = "integrations/${aws_apigatewayv2_integration.app.id}"
  authorization_type = "AWS_IAM"
}

resource "aws_apigatewayv2_stage" "default" {
  api_id      = aws_apigatewayv2_api.app.id
  name        = "$default"
  auto_deploy = true
}

resource "aws_lambda_permission" "api" {
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.app.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.app.execution_arn}/*/*"
}
```

Use só o gatilho que o projeto precisa. Na fila, `visibility_timeout_seconds` deve ser maior ou igual ao `timeout` (`terraform-aws-sqs-sns`). Para API pública, decida a autorização com o usuário.

## 5. Checklist

- [ ] Role com o mínimo (e VPC access se em VPC)
- [ ] `timeout` e `memory_size` declarados conforme a função (pergunte ao usuário)
- [ ] Com SQS: visibility timeout da fila ≥ timeout da função
- [ ] `aws_lambda_permission` com `source_arn`
- [ ] Log group com retenção
- [ ] API: `authorization_type` decidido (padrão é `NONE`)
