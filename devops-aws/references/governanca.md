# Governança, multi-conta, backup e Well-Architected

Fontes (lidas em 09/12/2026): AWS Whitepaper "Organizing Your AWS Environment Using Multiple Accounts" (abril de 2025), páginas de boas-vindas dos pilares Reliability e Security do Well-Architected, e a documentação do provider de `aws_cloudtrail`, `aws_config_*`, `aws_guardduty_detector`, `aws_backup_*`, `aws_organizations_*`, `aws_securityhub_account`. Recursos: `terraform-aws/references/governance.md`.

**Lacunas conhecidas**: as subpáginas dos pilares (REL02, REL06, REL07, REL09–REL13, SEC03–SEC09) **não puderam ser lidas** (404 ou página vazia); a página de boas práticas da conta de gerenciamento do AWS Organizations não foi localizada; não há página da AWS sobre CloudTrail, Config, GuardDuty ou Backup lida aqui, só o provider. Esta referência **não inventa** as boas práticas dessas subpáginas: peça ao usuário o link se precisar delas.

## Multi-conta (whitepaper)

- Uma conta AWS é uma **fronteira de isolamento** de identidade e acesso; por padrão não há acesso entre contas. A AWS recomenda **várias contas para separar cargas de trabalho**, não uma só. O número ideal vai de poucas a milhares e a cobrança depende do uso, não do número de contas.
- Citada: manter uma OU de segurança limpa que siga os requisitos do AWS Control Tower.
- O guia de Terraform da AWS (`estrutura-aws.md`) alinha com isso: **backends separados por ambiente, idealmente em contas separadas**, e `allowed_account_ids` em cada provider.

## Pilares do Well-Architected (áreas, conforme as páginas de boas-vindas)

- **Reliability**: *Fundações* (gerenciar cotas e restrições de serviço; planejar a topologia de rede); *Arquitetura de workload* (desenho de serviço; interações distribuídas para evitar falhas; interações para mitigar ou suportar falhas); *Gestão de mudança* (monitorar recursos; **adaptar-se a mudanças de demanda**; implementar mudanças); *Gestão de falhas* (**backup de dados**; **isolamento de falhas**; resistir a falhas de componentes; testar a confiabilidade; planejar DR).
- **Security**: *Governança e operações* (operar a carga com segurança; detecção; resposta a incidentes); *Identidade e acesso* (gestão de identidade; gestão de permissões); *Proteção de dados* (classificação; **dados em repouso**; **dados em trânsito**); *Proteção de infraestrutura e aplicação* (**proteção de redes**; proteção de compute; segurança de aplicação).
- A página do framework também recomenda infraestrutura como código e **guardrails automatizados** (SCPs, permission boundaries, regras do Config) e registrar decisões como ADRs.

Como a skill usa isso: cada decisão de `devops-aws` que cita esses pilares (multi-AZ, backups, redes privadas, criptografia) já tem a página de serviço como fonte; os pilares dão o enquadramento, não o detalhe.

## O que o provider documenta (para quando o usuário pedir)

- **CloudTrail** (`aws_cloudtrail`): `enable_log_file_validation` padrão false; multi-região e organização têm regras de criação; `event_selector` conflita com `advanced_event_selector`. O guia de Terraform da AWS (`backend.html`) recomenda, para o bucket de state, eventos de dados limitados ao bucket por seletor avançado e `enable_log_file_validation = true`.
- **Config** (`aws_config_configuration_recorder`): o recurso não inicia o recorder; regras exigem um recorder existente.
- **GuardDuty**: apagar o detector remove os findings (suspender com `enable = false` preserva os dados).
- **Backup**: `aws_backup_vault`, `aws_backup_plan` (cron, lifecycle com `delete_after` ≥ 90 dias maior que `cold_storage_after`), `aws_backup_selection` (por ARN ou por tag).
- **Organizations**: criar e gerenciar contas só a partir da conta raiz da organização; apagar `aws_organizations_account` só remove da organização, a menos que `close_on_deletion = true`.
