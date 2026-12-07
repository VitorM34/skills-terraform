# Terraform Skills for AI Agents

Skills para o Claude Code criar e revisar infraestrutura com **Terraform**. Todo o conteúdo vem da documentação oficial da HashiCorp (https://developer.hashicorp.com/terraform, docs v1.17.x) e da documentação de cada provider. Cada skill cita a página de origem.

## Skills

| Skill | Para quê | Fonte |
|---|---|---|
| `devops` | Roteador: `/devops <nuvem> <pedido>` para projetar e montar infraestrutura | este conjunto |
| `devops-digitalocean` | Engenheiro de DevOps da DigitalOcean: arquitetura que escala (VPC, firewall, autoscale, load balancer, banco, alertas) e Terraform | Docs da DigitalOcean |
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

Próximas: `devops-aws`, `devops-azure` (cada uma com sua referência de recursos).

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
