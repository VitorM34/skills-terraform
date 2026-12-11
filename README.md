# Terraform Skills for AI Agents

Skills para o Claude Code criar e revisar infraestrutura com **Terraform**. Todo o conteúdo vem da documentação oficial da HashiCorp (https://developer.hashicorp.com/terraform, docs v1.17.x) e da documentação de cada provider. Cada skill cita a página de origem.

## Skills

| Skill | Para quê | Fonte |
|---|---|---|
| `devops` | Roteador: `/devops <nuvem> <pedido>` para projetar e montar infraestrutura | este conjunto |
| `devops-digitalocean` | Engenheiro de DevOps da DigitalOcean: arquitetura que escala (VPC, firewall, autoscale, load balancer, banco, alertas) e Terraform | Docs da DigitalOcean |
| `devops-aws` | Engenheiro de DevOps da AWS: arquitetura que escala (VPC multi-AZ, NAT, ALB, Auto Scaling, RDS, S3, alarmes) e Terraform | Docs da AWS e do provider |
| `terraform` | Roteador: `/terraform <nuvem> <pedido>` para o código Terraform | este conjunto |
| `terraform-project-structure` | Arquivos, nomes, formatação, versões, lock file, ambientes | Style Guide |
| `terraform-modules` | Estrutura, providers, composição e refatoração de módulos | Modules develop |
| `terraform-variables-outputs` | `variable`, `output`, `locals` | Values |
| `terraform-resources` | `count`, `for_each`, `lifecycle`, `import`, `moved` | Language |
| `terraform-state-backends` | State, lock, backends, workspaces | State, Backend |
| `terraform-security` | `sensitive`, `ephemeral`, segredos | Manage sensitive data |
| `terraform-testing` | `fmt`, `validate`, `terraform test`, `check` | CLI, Tests |
| `terraform-ci-cd` | `plan`/`apply` em automação | Tutorial de automação |
| `terraform-digitalocean` | Referência dos recursos do provider (VPC, Droplet, DOKS, bancos, Spaces, DNS) | Docs do provider |

| `terraform-aws` | Referência dos recursos do provider AWS (rede, EC2, Auto Scaling, ALB, RDS, Aurora, S3, Route 53, IAM, ECS, EKS, ECR, Lambda, CloudFront, WAF, ElastiCache, SQS, Backup, CloudTrail) | Docs do provider |

### AWS: uma skill por serviço

Cada uma explica como construir o serviço com Terraform: decisões, ordem dos recursos, código base da documentação, armadilhas e checklist.

| Skill | Serviço |
|---|---|
| `terraform-aws-vpc` | VPC, subnets, NAT, rotas, endpoints, Flow Logs |
| `terraform-aws-security-groups` | Security groups |
| `terraform-aws-ec2` | EC2, EBS, Session Manager |
| `terraform-aws-autoscaling` | Auto Scaling Group, launch template |
| `terraform-aws-alb` | Elastic Load Balancing (ALB, notas de NLB) |
| `terraform-aws-ecs` | ECS com Fargate |
| `terraform-aws-ecr` | ECR |
| `terraform-aws-eks` | EKS |
| `terraform-aws-s3` | S3 |
| `terraform-aws-rds` | RDS e RDS Proxy |
| `terraform-aws-aurora` | Aurora |
| `terraform-aws-elasticache` | ElastiCache (Valkey/Redis) |
| `terraform-aws-iam` | IAM, KMS, Secrets Manager |
| `terraform-aws-route53-acm` | Route 53 e ACM |
| `terraform-aws-cloudwatch` | Alarmes, SNS, log groups |
| `terraform-aws-lambda` | Lambda e API Gateway HTTP |
| `terraform-aws-cloudfront` | CloudFront e WAF |
| `terraform-aws-sqs-sns` | SQS e SNS |
| `terraform-aws-governance` | CloudTrail, Config, GuardDuty, Backup, Organizations |

Uso: `/terraform-aws-s3 crie um bucket para uploads` ou `/terraform aws s3 ...`.

Próxima: `devops-azure` (com `terraform-azure` como referência de recursos).

## Instalação

```bash
./install.sh                      # todos os projetos (~/.claude/skills)
./install.sh /caminho/do/projeto  # um projeto só
```

Reinicie a sessão do Claude Code depois.

## Como usar

O que vem depois de `/terraform` é argumento (o Claude Code só tem uma barra por comando):

```text
/devops digitalocean monte uma infra básica que escala: servidores, banco e load balancer
```

Ou chame direto: `/devops-digitalocean ...`. A skill escreve o Terraform e roda `fmt`, `validate` e `plan`; **não roda `apply`**.

## Princípios

- **Só documentação oficial**: nada de regra sem fonte. Onde a doc não cobre, a skill diz.
- **O projeto vem primeiro**: o que já existe no código é verificado antes de gerar.
- **Nunca `apply` sem pedido**: a skill roda `fmt`, `validate` e `plan`; criar recurso real é decisão do usuário.
