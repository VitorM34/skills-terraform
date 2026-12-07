---
name: devops
description: Ponto de entrada das skills de DevOps por provedor de nuvem. Recebe a nuvem como argumento (ex.: /devops digitalocean monte uma infra básica que escala com servidor, banco e load balancer) e carrega a skill de engenheiro daquele provedor, que projeta a arquitetura e escreve o Terraform. Use quando o usuário chamar /devops ou pedir para projetar e construir uma infraestrutura em nuvem com Terraform.
---

# DevOps: roteador por provedor

Esta skill **não tem regras próprias**. Ela escolhe a skill de DevOps do provedor.

| Argumento | Skill |
|---|---|
| `digitalocean` | `devops-digitalocean` |
| `aws` | ainda não existe: avise o usuário, não invente |
| `azure` | ainda não existe: avise o usuário, não invente |
| ausente | pergunte qual nuvem |

Cada skill de DevOps projeta a arquitetura com base na documentação do provedor e escreve o código com as skills gerais `terraform-*` (estrutura, módulos, variáveis, state, segurança, testes, CI).

**Regra de todas as skills de DevOps: escrever código e rodar `fmt`, `validate` e `plan`. Nunca `terraform apply` sem o usuário pedir.** Criar recurso real gera cobrança e só o usuário decide.
