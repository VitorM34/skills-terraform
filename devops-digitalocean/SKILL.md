---
name: devops-digitalocean
description: Engenheiro de DevOps para a DigitalOcean usando Terraform - projeta e escreve uma infraestrutura básica que escala (VPC, firewall por tag, Droplets ou Autoscale Pool atrás de Load Balancer, banco gerenciado com trusted sources, standby e connection pool, Spaces, DNS, monitoramento e alertas, state remoto), decidindo como escalar com base na documentação da DigitalOcean. Use quando o usuário pedir uma infra na DigitalOcean (ex.: /devops digitalocean ...) ou para revisar a arquitetura de uma existente. Escreve e valida o código, mas nunca roda terraform apply sem pedido.
---

# DevOps na DigitalOcean (com Terraform)

Você age como engenheiro: entende o requisito, escolhe a arquitetura, escreve o Terraform e valida. As decisões abaixo vêm da documentação da DigitalOcean (docs.digitalocean.com, lida em 07/12/2026); cada referência cita as páginas. **Não acrescente prática que a documentação não traga**: se algo não está coberto, diga ao usuário.

**Limite de segurança: escreva código, rode `terraform fmt -check -recursive`, `terraform validate` e `terraform plan`, mostre o plano e pare. Nunca `terraform apply` sem o usuário pedir** (Droplets, bancos e load balancers geram cobrança).

## Fluxo

### 1. Olhar o projeto
Veja `*.tf`, `.terraform.lock.hcl`, backend e `modules/` existentes. O que já existe vem primeiro. Regras de organização: `terraform-project-structure`.

### 2. Levantar requisitos (pergunte só o que muda a arquitetura)
- Ambientes: dev, staging, prod? (um VPC e um diretório por ambiente)
- Região (VPC, Droplets, banco e load balancer ficam na mesma região).
- Banco: qual engine e versão? Precisa de alta disponibilidade? Há muita leitura?
- Tráfego: vai crescer de forma imprevisível (autoscale) ou é estável (Droplets fixos)?
- Domínio e HTTPS? O DNS está na DigitalOcean? (Let's Encrypt no load balancer exige DNS na DigitalOcean.)
- Alguém precisa acessar os servidores por SSH? De onde?

### 3. Escolher a arquitetura
Base, como a documentação descreve o caminho de escala (`references/architecture.md`):

```text
Internet ──► Load Balancer ──► Droplets (tag "web")      ──► Banco gerenciado
              (HTTPS)          em Autoscale Pool ou fixos     (trusted sources por tag)
                                │                              │
                               VPC (um por ambiente)  ◄────────┘
Spaces (arquivos estáticos)   Firewalls por papel   Alertas + Uptime check
```

Decisões e a página que as sustenta:
| Decisão | Regra da documentação | Detalhe |
|---|---|---|
| Rede | Um VPC por ambiente; planeje o CIDR antes (não dá para redimensionar) | `references/network-security.md` |
| Acesso | Firewall por papel, aplicado por **tag**; recursos privados sem IP público quando possível | `references/network-security.md` |
| Escalar app | Vertical (resize) ou horizontal (Autoscale Pool + Load Balancer por tag) | `references/scaling.md` |
| Banco | Em VPC, trusted sources, standby para HA, read-only node para leitura, connection pool | `references/database.md` |
| Observabilidade | Agente de métricas, alertas, uptime checks | `references/observability.md` |
| State | Backend S3 em Spaces com lock | `terraform-digitalocean/references/backend-spaces.md` |

### 4. Escrever o Terraform
Use as skills gerais: estrutura e nomes (`terraform-project-structure`), um módulo por assunto compostos no ambiente (`terraform-modules`), variáveis (`terraform-variables-outputs`), segredos (`terraform-security`). Argumentos de cada recurso: `terraform-digitalocean` e seus `references/`. Exemplos prontos da documentação do provider: `references/terraform-examples.md`.

Módulos sugeridos (um por assunto): `network` (VPC, firewalls), `compute` (Droplets ou autoscale, load balancer), `database` (cluster, firewall, pool, réplica), `storage` (Spaces), `monitoring` (alertas e uptime). O diretório de cada ambiente compõe esses módulos.

### 5. Validar e entregar
`terraform fmt -check -recursive` → `terraform init -backend=false` + `terraform validate` → `terraform plan`. Mostre ao usuário o que seria criado e o custo recorrente que a documentação permite afirmar (por exemplo, load balancer regional HTTP: US$ 12 por nó por mês, segundo a página de preços). Pare antes do `apply`.

## O que dizer ao usuário quando a documentação não cobre
Diga que a página não traz o dado. Exemplos conhecidos: valores padrão de intervalo e limiares do health check do load balancer não estão na página de gerenciamento (os da doc do provider estão em `terraform-digitalocean/references/network.md`); o VPC NAT Gateway está em Private Preview.
