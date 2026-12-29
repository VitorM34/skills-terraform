---
name: terraform-aws-iam
description: Como construir IAM na AWS com Terraform do jeito certo - roles com trust policy, aws_iam_policy_document, anexos de policy, instance profile, privilégio mínimo, roles em vez de usuários e credenciais do próprio Terraform (SSO, OIDC, assume_role), seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar roles, policies ou permissões na AWS.
---

# IAM com Terraform

Fontes (lidas em 09/12/2026): AWS Prescriptive Guidance Terraform (`security.html`), RDS (`CHAP_BestPractices.Security`), ECS (`task-iam-roles`, `task_execution_IAM_role`) e o provider (`index.html.markdown`, `r/iam_role`, `r/iam_instance_profile`, `r/iam_role_policy_attachment`, `r/kms_key`, `r/secretsmanager_secret`).

## 1. Regras da documentação

- **Privilégio mínimo**: comece com política vazia e adicione serviços e ações; use o IAM Access Analyzer (gerar política a partir do CloudTrail, `aws accessanalyzer validate-policy` no pipeline); permita só as APIs necessárias em recursos específicos.
- **Roles em vez de usuários IAM** (credenciais temporárias). Chaves de acesso com mais de 90 dias devem ser revogadas.
- **Um role por função**: ex. no ECS, um task role por task definition/serviço; no RDS, usuários individuais, nunca root.
- Trust policies de serviço com condições quando a doc indica (ex.: ECS com `aws:SourceAccount` e `aws:SourceArn`).

## 2. Credenciais do próprio Terraform (guia da AWS + provider)

- Nada de chave estática no código (o provider avisa do risco de vazamento). Local: `aws sso login` ou `aws login`, perfil por `AWS_PROFILE`, **sem `profile` no provider de código compartilhado**.
- CI: **OIDC** (GitHub Actions com a condição `token.actions.githubusercontent.com:sub` restrita; GitLab restringindo `sub`); HCP Terraform com credenciais dinâmicas; EC2/CodeBuild com role.
- `assume_role { role_arn, session_name }` no provider; `allowed_account_ids` em todo provider.

## 3. Código base (exemplos da documentação do provider)

```hcl
data "aws_iam_policy_document" "assume_role" {
  statement {
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }

    actions = ["sts:AssumeRole"]
  }
}

resource "aws_iam_role" "role" {
  name               = "test-role"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json
}

data "aws_iam_policy_document" "policy" {
  statement {
    effect    = "Allow"
    actions   = ["ec2:Describe*"]
    resources = ["*"]
  }
}

resource "aws_iam_policy" "policy" {
  name        = "test-policy"
  description = "A test policy"
  policy      = data.aws_iam_policy_document.policy.json
}

resource "aws_iam_role_policy_attachment" "test-attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.policy.arn
}

resource "aws_iam_instance_profile" "test_profile" {
  name = "test_profile"
  role = aws_iam_role.role.name
}
```

`ec2:Describe*` em `"*"` é do exemplo da doc: restrinja ações e recursos ao necessário.

## 4. Armadilhas do provider

- `inline_policy` e `managed_policy_arns` de `aws_iam_role` estão **deprecados** e incompatíveis com `aws_iam_role_policy` e `aws_iam_role_policy_attachment`: use os recursos separados.
- `aws_iam_role_policy_attachment` conflita com `aws_iam_policy_attachment` (diff permanente).
- `max_session_duration` padrão 1 h (1 a 12 h). Nome do instance profile único.
- KMS: toda chave precisa de key policy; não defina a policy inline e com `aws_kms_key_policy` ao mesmo tempo; `enable_key_rotation` padrão false.
- Secrets Manager: `aws_secretsmanager_secret` gerencia só metadados; o valor vai em `aws_secretsmanager_secret_version` (e o data source de valor grava no state).

## 5. Permissions boundary e confused deputy

Fontes (lidas em 28/12/2026): https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html , https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html

- `permissions_boundary` em `aws_iam_role`: teto de permissões para roles criados por times. Não concede nada sozinho.
- Sempre que um serviço da AWS recebe permissão sobre um recurso seu, restrinja com `aws:SourceArn`, `aws:SourceAccount` ou `aws:SourceOrgID`. Para terceiros, use `sts:ExternalId`.

```hcl
variable "boundary_arn" { type = string }
variable "source_account_id" { type = string }

data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["vpc-flow-logs.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [var.source_account_id]
    }
  }
}

resource "aws_iam_role" "bounded" {
  name                 = "flow-logs-bounded"
  assume_role_policy   = data.aws_iam_policy_document.trust.json
  permissions_boundary = var.boundary_arn
}
```

O exemplo é o role de VPC Flow Logs (https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-iam-role.html). Nem todo serviço envia essas chaves: confira na página do serviço antes de aplicar, porque sem a chave o assume falha.

## 6. CI sem chave, roles de serviço e revisão

- `aws_iam_openid_connect_provider` (`url`, `client_id_list`): exemplo completo para GitHub em `terraform-ci-cd`.
- `aws_iam_service_linked_role` (`aws_service_name`): para serviços que exigem o role antes de funcionar.
- Revise periodicamente usuários, roles, permissões e chaves sem uso pela informação de último acesso do IAM.

## 7. Checklist

- [ ] Trust policy com o serviço certo e condições recomendadas
- [ ] Policies com ações e recursos mínimos (sem `*` sem motivo)
- [ ] Anexos com `aws_iam_role_policy_attachment`, sem argumentos deprecados
- [ ] Terraform autenticando por SSO/OIDC/role, com `allowed_account_ids`
