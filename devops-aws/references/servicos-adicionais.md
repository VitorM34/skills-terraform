# Serviços adicionais: Lambda, CloudFront, WAF, ElastiCache, SQS

Fontes (docs.aws.amazon.com, lidas em 09/12/2026): Lambda (`lambda/latest/dg/best-practices`, `configuration-vpc`, `lambda-concurrency`, `lambda-intro-execution-role`), CloudFront (`private-content-restricting-access-to-s3`, `using-https`, `cache-key-understand-cache-policy`), WAF (`aws-managed-rule-groups`), ElastiCache (`AutoFailover`, `in-transit-encryption`, `at-rest-encryption`), SQS (`sqs-dead-letter-queues`, `sqs-visibility-timeout`). Recursos: `terraform-aws/references/serverless-edge-messaging.md`.

**Lacunas**: a página de associação do WAF (`web-acl-association`) veio vazia; as páginas de boas práticas do ElastiCache e do SQS são só índices; as subpáginas de HTTPS do CloudFront e das regras gerenciadas do WAF não foram lidas.

## Lambda

- Boas práticas: reutilizar o ambiente de execução; código idempotente; evitar recursão (concorrência reservada 0 para interromper); ajustar memória com os dados de memória usada; **para SQS, o tempo da função não pode exceder o visibility timeout da fila** (a criação da função falha; a atualização pode causar duplicatas); janela de batching até 5 min; lote de até 6 MB; resposta parcial de batch; concorrência provisionada tem custo.
- **Concorrência**: padrão de 1.000 por região na conta (900 reservável, 100 sempre sem reserva); escala de 1.000 ambientes por 10 s por função.
- **Em VPC**: o role precisa de `AWSLambdaVPCAccessExecutionRole` (ou as permissões de ENI); ENIs Hyperplane; remover ENIs pode levar até 20 minutos; IPv6 exige subnets dual-stack (desligado por padrão).
- Execution role: trust em `lambda.amazonaws.com`; use o IAM Access Analyzer para chegar ao menor privilégio.

## CloudFront e WAF

- **Origem S3 privada**: a AWS recomenda **OAC** (origin access control) em vez de OAI; use Object Ownership "bucket owner enforced"; OAC não serve para endpoint de website; `always` para assinatura; a política do bucket usa a condição `AWS:SourceArn` da distribuição; com SSE-KMS, a key policy precisa permitir `cloudfront.amazonaws.com`.
- **Cache policy**: min TTL vale mesmo com `no-cache` se maior que 0; max TTL só com `Cache-Control`/`Expires`; os três em 0 desligam o cache.
- **WAF**: regras gerenciadas da AWS devem ser testadas antes em não produção e **não substituem a segurança própria**. Recursos associáveis incluem CloudFront, ALB, API Gateway REST, AppSync e Cognito; a propagação leva de segundos a minutos; **para CloudFront, uma distribuição padrão tem um web ACL**, e o CloudFront permite requisições se o WAF der erro interno (os serviços regionais negam). Provider: use `web_acl_id` na distribuição, não `aws_wafv2_web_acl_association`.

## ElastiCache

- **Multi-AZ** recomendado; exige réplica em outra AZ; em modo cluster, Multi-AZ vem ligado e o failover automático é obrigatório; o failover promove a réplica com menor atraso (tipicamente segundos); a replicação é **assíncrona e pode perder dados**.
- **Criptografia em trânsito**: definida na criação nos clusters baseados em nós; só VPC; TLS mínimo 1.2 (a partir de 28/04/2026) e endpoints públicos exigem TLS 1.3. **Em repouso**: definida na criação; se a chave CMK for apagada ou desativada, o cache fica irrecuperável (espera mínima de 7 dias para apagar a chave); rotação manual não é suportada.

## SQS

- **Dead-letter queue**: mesma conta e região; `maxReceiveCount` é o número de recebimentos antes de mover; a retenção da DLQ deve **exceder** a da fila de origem; política de redrive: `allowAll` (padrão), `byQueue` (até 10 ARNs) ou `denyAll`.
- **Visibility timeout**: padrão 30 s (0 a 43.200 s); limite de 12 horas desde o primeiro recebimento; comece curto e estenda com heartbeat; filas padrão são "ao menos uma vez" (há duplicatas), FIFO bloqueia o grupo de mensagens enquanto há mensagem em voo.
