---
name: terraform-aws-s3
description: Como construir buckets Amazon S3 com Terraform do jeito certo - bucket privado com Block Public Access, ACLs desativadas (bucket owner enforced), versionamento, criptografia (SSE-S3 ou SSE-KMS), política exigindo TLS, logs e os recursos aws_s3_bucket_* separados, seguindo a documentação da AWS e do provider hashicorp/aws. Use sempre que a tarefa criar ou revisar um bucket S3, inclusive o bucket de state do Terraform.
---

# S3 com Terraform

Fontes (lidas em 09/12/2026): S3 User Guide (`security-best-practices`, `access-control-block-public-access`), AWS Prescriptive Guidance Terraform (`backend.html`, `security.html`) e o provider (`r/s3_bucket`, `r/s3_bucket_public_access_block`, `r/s3_bucket_versioning`, `r/s3_bucket_server_side_encryption_configuration`, `r/kms_key`).

## 1. Regras da documentação (boas práticas de segurança do S3)

- **ACLs desativadas**: Object Ownership "bucket owner enforced" (padrão em buckets novos); a AWS recomenda, salvo necessidade de ACL por objeto.
- **Não público**: use **S3 Block Public Access**, as quatro opções ligadas na conta e em cada bucket; revise políticas com `"Principal": "*"`.
- **Criptografia em repouso**: SSE-S3 já é padrão em todo bucket; SSE-KMS se precisar de chave própria. SSE-C desativado por padrão em buckets novos desde abril de 2026 (manter desativado).
- **Em trânsito**: só HTTPS, com política negando requisições quando `aws:SecureTransport` é falso.
- **Versionamento** recomendado (exigido para replicação). Object Lock para WORM.
- **VPC endpoint** para tráfego de dentro do VPC (endpoint de gateway sem custo; `terraform-aws-vpc`).
- Monitoramento: logs de acesso, eventos de dados no CloudTrail, AWS Config.

## 2. Recursos e ordem

1. `aws_s3_bucket` (só nome, tags, `force_destroy`, `object_lock_enabled`)
2. `aws_s3_bucket_public_access_block` (as 4 opções **true**; o padrão do provider é false)
3. `aws_s3_bucket_ownership_controls` (bucket owner enforced) — o recurso existe no provider, mas a página dele **não foi lida**: confirme os argumentos antes
4. `aws_s3_bucket_versioning`
5. `aws_s3_bucket_server_side_encryption_configuration` (e `aws_kms_key` se for KMS)
6. `aws_s3_bucket_policy` negando sem TLS (página do recurso **não lida**; a regra vem do guia da AWS)

**Não use** os argumentos inline deprecados de `aws_s3_bucket` (`acl`, `versioning`, `server_side_encryption_configuration`, `lifecycle_rule`, `policy`, `logging`, `website` etc.): use os recursos `aws_s3_bucket_*`. Não misture o bloco deprecado com o recurso separado no mesmo bucket.

## 3. Código base (exemplos da documentação do provider)

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "example"
}

resource "aws_s3_bucket_public_access_block" "example" {
  bucket = aws_s3_bucket.example.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "versioning_example" {
  bucket = aws_s3_bucket.example.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_kms_key" "mykey" {
  description             = "This key is used to encrypt bucket objects"
  deletion_window_in_days = 10
}

resource "aws_s3_bucket_server_side_encryption_configuration" "example" {
  bucket = aws_s3_bucket.mybucket.id

  rule {
    apply_server_side_encryption_by_default {
      kms_master_key_id = aws_kms_key.mykey.arn
      sse_algorithm     = "aws:kms"
    }
  }
}
```

O exemplo de versionamento da doc também cria `aws_s3_bucket_acl` com `acl = "private"`; com ACLs desativadas (recomendação da AWS) esse recurso não é usado. `sse_algorithm`: `AES256`, `aws:kms`, `aws:kms:dsse`. O guia de Terraform da AWS recomenda SSE-KMS com **S3 Bucket Key** (`bucket_key_enabled = true` no `rule`) para o bucket de state.

## 4. Armadilhas

- Nome do bucket: minúsculas, até 63 caracteres; força recriação se mudar.
- `force_destroy = true` apaga **todos** os objetos, inclusive com lock, sem recuperação.
- Versionamento: não volta para `Disabled` (só `Suspended`); a AWS pede 15 min após ligar antes de gravar.
- Destruir `aws_s3_bucket_server_side_encryption_configuration` volta à criptografia padrão; destruir `aws_s3_bucket_versioning` suspende.
- Block Public Access não altera políticas existentes; remover o bloqueio pode tornar público de novo.
- `aws_kms_key`: `enable_key_rotation` padrão false; `deletion_window_in_days` 7 a 30.

## 5. Bucket de state do Terraform (guia da AWS)

Versionamento, SSE-KMS com Bucket Key, política negando sem TLS, Block Public Access, bucket owner enforced, CloudTrail com eventos de dados só desse bucket, e o role do Terraform acessando só o objeto de state, o `.tflock` e a chave KMS. Backend: `terraform-state-backends` e `devops-aws/references/estrutura-aws.md`.

## 6. Checklist

- [ ] Block Public Access com as 4 opções true
- [ ] ACLs desativadas (bucket owner enforced)
- [ ] Versionamento `Enabled`
- [ ] Criptografia declarada (SSE-S3 ou SSE-KMS com Bucket Key)
- [ ] Política exigindo TLS
- [ ] Nenhum argumento inline deprecado em `aws_s3_bucket`
