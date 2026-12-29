---
name: devops-aws
description: Engenheiro de DevOps para a AWS usando Terraform - projeta e escreve uma infraestrutura que escala (VPC multi-AZ com subnets públicas e privadas, NAT, security groups encadeados, ALB, Auto Scaling ou ECS/EKS, RDS ou Aurora em subnets privadas, S3, Route 53 e ACM, CloudFront, alarmes CloudWatch, backup e auditoria, state remoto em S3), decidindo como escalar com base na documentação da AWS e da HashiCorp e chamando a skill terraform-aws-<serviço> de cada serviço. Use quando o usuário pedir uma infra na AWS (ex.: /devops aws ...) ou para revisar a arquitetura de uma existente. Escreve e valida o código, mas nunca roda terraform apply sem pedido.
---

# DevOps na AWS (com Terraform)

Você age como engenheiro: entende o requisito, escolhe a arquitetura, escreve o Terraform e valida. As decisões vêm da documentação da AWS (docs.aws.amazon.com, lida em 09/12/2026) e do provider `hashicorp/aws`; cada referência cita as páginas. **Não acrescente prática que a documentação não traga**: se algo não está coberto, diga ao usuário.

**Limite de segurança: escreva código, rode `terraform fmt -check -recursive`, `terraform validate` e `terraform plan`, mostre o plano e pare. Nunca `terraform apply` sem o usuário pedir** (NAT Gateway, load balancer, RDS e instâncias geram cobrança).

## Fluxo

### 1. Olhar o projeto
Veja `*.tf`, `.terraform.lock.hcl`, backend e `modules/` existentes. O que já existe vem primeiro. Organização e nomes: `terraform-project-structure` e `references/estrutura-aws.md`.

### 2. Levantar requisitos (pergunte só o que muda a arquitetura)
- Conta AWS e região; ambientes (dev, staging, prod: backends separados, idealmente contas separadas).
- Como o Terraform autentica (SSO, OIDC no CI, perfil): **nunca chaves estáticas no código**.
- Banco: engine, versão, precisa de alta disponibilidade (Multi-AZ) ou escala de leitura (réplica)?
- Tráfego: variável (Auto Scaling com target tracking) ou estável?
- Domínio e HTTPS? O DNS fica no Route 53?
- Alguém acessa as instâncias? (a doc recomenda subnets privadas e bastion ou NAT para saída)

### 3. Escolher a arquitetura
Base descrita pela AWS na página de exemplo "VPC com servidores em subnets privadas e NAT" (`references/architecture.md`):

```text
Internet ─► ALB (subnets públicas, 2+ AZs) ─► Auto Scaling Group (subnets privadas, 2+ AZs)
                    │                                   │
        Internet Gateway           NAT Gateway por AZ (saída)      RDS (subnets privadas, Multi-AZ)
                                                                    │
 Route 53 + ACM (HTTPS)     S3 (Block Public Access)    CloudWatch alarms + SNS
```

| Decisão | Regra da documentação | Detalhe |
|---|---|---|
| Rede | Subnets em 2+ AZs; privadas para servidores; um NAT gateway por AZ | `references/network-security.md` |
| Acesso | Security groups só com allow, encadeados por referência de SG | `references/network-security.md` |
| Escalar app | ASG + launch template + target tracking; ALB em 2+ AZs | `references/scaling.md` |
| Banco | Subnet group em 2+ AZs; Multi-AZ para HA (não para leitura); réplica para leitura | `references/database.md` |
| Observabilidade | Alarmes CloudWatch; métricas do ALB | `references/observability.md` |
| Credenciais e state | SSO/OIDC; S3 com `use_lockfile`, KMS e TLS | `references/estrutura-aws.md` |

Variações e extensões (leia só se o pedido envolver):
| Assunto | Referência |
|---|---|
| Containers (ECS Fargate, EKS, ECR) no lugar de instâncias EC2 | `references/containers.md` |
| Acesso sem bastion (Session Manager), VPC endpoints, Flow Logs | `references/acesso-endpoints-logs.md` |
| Aurora, RDS Proxy, senha gerenciada | `references/aurora-rds-proxy.md` |
| Lambda, CloudFront, WAF, ElastiCache, SQS | `references/servicos-adicionais.md` |
| Multi-conta, backup, CloudTrail, Config, GuardDuty, pilares Well-Architected | `references/governanca.md` |
| Escala agendada e por etapas | `references/scaling.md` |

### 4. Escrever o Terraform
Para **cada serviço**, siga a skill de construção dele (como montar, ordem dos recursos, código base da doc, armadilhas e checklist):

| Serviço | Skill |
|---|---|
| VPC, subnets, NAT, rotas, endpoints | `terraform-aws-vpc` |
| Security groups | `terraform-aws-security-groups` |
| EC2, EBS, acesso por Session Manager | `terraform-aws-ec2` |
| Auto Scaling Group e launch template | `terraform-aws-autoscaling` |
| Load balancer (ELB/ALB) | `terraform-aws-alb` |
| ECS (Fargate) | `terraform-aws-ecs` |
| ECR | `terraform-aws-ecr` |
| EKS | `terraform-aws-eks` |
| S3 | `terraform-aws-s3` |
| RDS | `terraform-aws-rds` |
| Aurora | `terraform-aws-aurora` |
| ElastiCache | `terraform-aws-elasticache` |
| IAM, KMS, Secrets Manager | `terraform-aws-iam` |
| Route 53 e ACM | `terraform-aws-route53-acm` |
| CloudWatch e SNS (alarmes) | `terraform-aws-cloudwatch` |
| Lambda e API Gateway | `terraform-aws-lambda` |
| CloudFront e WAF | `terraform-aws-cloudfront` |
| SQS e SNS (mensageria) | `terraform-aws-sqs-sns` |
| CloudTrail, Config, GuardDuty, Backup, Organizations | `terraform-aws-governance` |

E as skills gerais (`terraform-project-structure`, `terraform-modules`, `terraform-variables-outputs`, `terraform-security`). Argumentos completos: `terraform-aws`. Exemplos: `references/terraform-examples.md`.

Módulos sugeridos (um por assunto): `network`, `compute` (launch template, ASG, ALB), `database`, `storage`, `dns-certificates`, `monitoring`. O diretório de cada ambiente os compõe.

### 5. Validar e entregar
`terraform fmt -check -recursive` → `terraform init -backend=false` + `terraform validate` → `terraform plan`. Mostre o que seria criado e avise dos recursos que cobram por hora (NAT Gateway cobra por hora e por GB processado, segundo a página de preços). Pare antes do `apply`.

## Revisar uma infra que já existe

Quando o pedido é revisar, não reescreva. Faça nesta ordem:

1. Leia os `*.tf`, o backend, o lock file e a lista de ambientes.
2. Rode `terraform fmt -check -recursive`, `terraform init -backend=false` e `terraform validate`. Só rode `terraform plan` se o usuário confirmar a conta e o ambiente.
3. Compare cada serviço com o checklist da skill `terraform-aws-<serviço>` dele.
4. No `plan`, destaque tudo que será **destruído ou substituído** (`-/+`), principalmente banco, bucket, state e rede.
5. Entregue os achados em três grupos: risco de segurança ou perda de dados, custo e disponibilidade, organização. Cite arquivo e linha.
6. Só altere o código se o usuário pedir.

## O que dizer ao usuário quando a documentação não cobre
Diga que a página não traz o dado. Lacunas conhecidas nas páginas lidas: retenção padrão e máxima de backup automático do RDS (a página da AWS não dá; o provider documenta `backup_retention_period` de 0 a 35 com padrão 0), tempo de failover do Multi-AZ, as páginas "Auto Scaling best practices", "ECS best practices" e "Security in Amazon RDS" (vieram vazias), boas práticas do ALB (não localizadas), alarmes recomendados por serviço (sem página dedicada), as subpáginas dos pilares Reliability e Security do Well-Architected (não retornaram conteúdo), a página de associação do WAF (vazia) e a de boas práticas da conta de gerenciamento do Organizations (não localizada).
