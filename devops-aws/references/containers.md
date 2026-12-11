# Containers: ECS (Fargate), EKS e ECR

Fontes (docs.aws.amazon.com, lidas em 09/12/2026): ECS Developer Guide (`service-auto-scaling`, `service-autoscaling-targettracking`, `fargate-task-networking`, `task-iam-roles`, `task_execution_IAM_role`, `service-load-balancing`, `deployment-circuit-breaker`, `deployment-type-ecs`); EKS (`best-practices/introduction`, `security`, `reliability`, `networking`, `karpenter`, `userguide/cluster-endpoint`, `managed-node-groups`, `access-entries`); ECR (`image-scanning`, `LifecyclePolicies`, `repository-policies`). **A página "Amazon ECS best practices" veio vazia**: não há aqui regras de tamanho de tarefa nem de logging da AWS. As páginas de segurança e confiabilidade do EKS trazem só visão geral, sem recomendações numeradas. Recursos: `terraform-aws/references/containers.md`.

## ECS com Fargate

- **Rede**: cada tarefa tem a própria ENI. Para puxar imagens, a tarefa precisa de rota para a internet (IP público, **NAT gateway** em subnet privada) ou de **endpoints de interface do ECR**. Até 16 subnets e 5 security groups por `awsvpcConfiguration`. Serviços Fargate usam **ALB ou NLB, com target type `ip`** (Classic não é suportado). A AWS recomenda ALB, salvo necessidade de NLB ou GWLB.
- **Dois papéis diferentes**:
  - *Task execution role*: usado pelo agente (puxar imagem do ECR, logs `awslogs`, segredos do Secrets Manager e SSM). Policy gerenciada `AmazonECSTaskExecutionRolePolicy`; trust em `ecs-tasks.amazonaws.com`.
  - *Task role*: permissões do código da aplicação. Recomendado **um role por task definition ou serviço, com o mínimo de permissões**; trust com `aws:SourceAccount` e `aws:SourceArn` recomendados (não há suporte a ARN de cluster específico em `aws:SourceArn`). A página avisa: "contêineres não são uma fronteira de segurança"; Fargate tem isolamento por tarefa, EC2 não.
- **Deploy**: rolling update por padrão. `minimumHealthyPercent` e `maximumPercent` controlam quantas tarefas podem sair e entrar; a página alerta que o scheduler precisa conseguir parar ou iniciar ao menos uma tarefa, ou o deploy pode travar. **Circuit breaker** (só no rolling update): reverte para o último deploy COMPLETED; limite padrão `BOUNDED_PERCENT` de 50% (mínimo 3, máximo 200); `resetOnHealthyTask` padrão true. Recomenda regra no EventBridge para `SERVICE_DEPLOYMENT_FAILED`.
- **Escala do serviço** (Application Auto Scaling): tipos target tracking, step, agendada, preditiva e por backlog de SQS. O ECS publica CPU e memória médias a cada 1 minuto. O escalonamento parte do **número real de tarefas em execução**. Mínimo 0 é permitido. Scale-in fica desligado durante deploys do ECS. **Não edite os alarmes que o serviço gerencia.** `ALBRequestCountPerTarget` não é suportado em blue/green.
- Logs: `aws_cloudwatch_log_group` com `retention_in_days` explícito.

## EKS

- **Rede** (guia de networking): VPC CNI é o padrão; subnets em ao menos 2 AZs com IPs livres; modo de prefixo para problemas de densidade de pods; IPv6 quando o espaço IPv4 se esgota.
- **Endpoint da API**: por padrão público ligado e privado desligado. Se restringir CIDRs públicos, a página recomenda ligar também o privado; privado exige `enableDnsHostnames` e `enableDnsSupport` no VPC. O security group do cluster controla o endpoint privado, não o público. Opções para API só privada: rede conectada (transit gateway), bastion EC2, Cloud9, CloudShell.
- **Acesso**: use **access entries** (forma recomendada de dar acesso à API do Kubernetes a principals IAM), com políticas de acesso da AWS ou grupos RBAC. Entradas do `aws-auth` ConfigMap não são migradas automaticamente.
- **Nós**: Auto Mode, Fargate, managed node groups ou nós autogerenciados. Em managed node group, o cliente faz o upgrade para a AMI mais nova; MNG **não** escala sozinho. Com apps com estado e EBS multi-AZ, um node group por AZ e `--balance-similar-node-groups` no cluster autoscaler. Subnets privadas precisam de NAT ou dos endpoints ECR API, ECR DKR e gateway do S3. Spot: tipos de instância flexíveis e vários node groups.
- **Karpenter** (guia): fixe a AMI em produção (alias com versão, não `@latest`); rode o controller no Fargate ou num node group, nunca num nó que ele gerencia; defina `limits` por NodePool; use TTL (`expireAfter`); diversifique tipos Spot; use fila de interrupção para Spot.
- **Upgrades e confiabilidade** (guia): o control plane roda em 3 AZs; para self-managed nodes, a página recomenda IaC e migrar (taint `NoSchedule` e drain) em vez de upgrade no lugar. As subpáginas de cluster autoscaler, Auto Mode e escalabilidade não foram lidas.

## ECR

- Scan: **enhanced** (Amazon Inspector, em push e contínuo) ou **basic** (manual e em push); trocar entre eles remove os scans existentes. No provider, `scan_on_push` não vem ligado.
- Lifecycle: imagens expiram em até 24 h depois de cumprir o critério; use a pré-visualização; uma imagem é expirada por no máximo uma regra; `tagPatternList` e `tagPrefixList` são mutuamente exclusivos.
- Política de repositório: o repositório e o IAM são somados (permitido se qualquer um permite, negado se qualquer um nega); `ecr:GetAuthorizationToken` precisa de IAM para qualquer push ou pull.

## O que a documentação não cobre (declare ao usuário)
Tamanho de tarefa e logging (página vazia), nomes exatos das métricas de target tracking do ECS (a página não os lista) e o plano de upgrade de EKS (subpáginas não lidas).
