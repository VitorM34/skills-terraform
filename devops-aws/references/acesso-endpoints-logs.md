# Acesso administrativo (SSM), VPC endpoints e Flow Logs

Fontes (docs.aws.amazon.com, lidas em 09/12/2026): Systems Manager (`session-manager`, `session-manager-prerequisites`, `session-manager-getting-started-instance-profile`, `setup-create-vpc`, `session-manager-auditing`), VPC PrivateLink (`concepts`, `vpc-endpoints-s3`, `vpc-endpoints-ddb`), VPC (`flow-logs`, `flow-logs-basics`, `flow-logs-limitations`). Recursos: `terraform-aws/references/network-ops-extras.md`.

## Session Manager (alternativa ao bastion e ao SSH)

- Benefícios segundo a página: controle de acesso centralizado por IAM; **sem portas de entrada, bastion ou chaves SSH**; console e CLI; port forwarding.
- Pré-requisitos: SSM Agent 2.3.68.0 ou mais novo (3.0.222.0 para port forwarding e SSH); CLI 1.16.12+ com o plugin do Session Manager; os nós precisam de saída HTTPS 443 para `ssm`, `ssmmessages` e `ec2messages` (ou endpoints de interface).
- **Permissões da instância**: o recomendado é a configuração de gerenciamento de host padrão da conta (`AmazonSSMManagedEC2InstanceDefaultPolicy`); a alternativa é um instance profile com a policy gerenciada **`AmazonSSMManagedInstanceCore`**. Provider: `aws_iam_role` + `aws_iam_role_policy_attachment` + `aws_iam_instance_profile` (exemplos em `terraform-examples.md`).
- **Subnets privadas**: endpoints de interface `com.amazonaws.<região>.ssm`, `ec2messages` e `ssmmessages` são recomendados (a página diz "recomendado", não obrigatório). O security group do endpoint precisa liberar a entrada 443 da subnet privada. A página também lista `ec2`, `s3` e, opcionalmente, `kms` e `logs`.
- Auditoria: o CloudTrail registra as chamadas de API; as sessões podem ir para S3 ou CloudWatch Logs (criptografia KMS opcional). **Logging de sessão não existe para port forwarding e SSH.**

## VPC endpoints

- **Gateway** (S3 e DynamoDB): **sem custo adicional**. Não funcionam a partir de rede local, VPC com peering em outra região nem transit gateway (use endpoint de interface). Cotas: 20 por região (ajustável) e 255 por VPC. Security group pode referenciar a prefix list do S3; NACL não. `aws:SourceIp` não vale através do endpoint (use `aws:VpcSourceIp`).
- **Interface**: custo adicional; acesso por DNS. Política padrão do endpoint: acesso total.
- Redução de custo do NAT (página de preços do NAT): endpoints de gateway ou de interface para serviços da AWS.

## VPC Flow Logs

- Registram o tráfego IP de ENIs, subnets ou do VPC; destinos CloudWatch Logs, S3 ou Firehose; não afetam vazão nem latência; os dados levam alguns minutos para aparecer. Há cobrança de ingestão e arquivamento.
- Limites: configuração e formato **não mudam depois de criados** (recrie); não registram tráfego de DNS da Amazon, metadados (169.254.169.254), sincronismo de hora, DHCP, ARP, ativação de licença Windows.
- Apagar o flow log interrompe a coleta e mantém os dados já gravados.
