---
name: terraform-modules
description: Como criar, estruturar, compor e refatorar módulos Terraform segundo a documentação da HashiCorp - estrutura padrão de módulo (README, main.tf, variables.tf, outputs.tf, modules/, examples/), providers dentro de módulos, composição e inversão de dependência, e refatoração com blocos moved. Use ao criar um módulo, decidir o que vira módulo, passar providers a um módulo ou renomear/mover recursos sem recriá-los.
---

# Módulos Terraform

Fontes (docs v1.17.x):
- https://developer.hashicorp.com/terraform/language/modules/develop
- https://developer.hashicorp.com/terraform/language/modules/develop/structure
- https://developer.hashicorp.com/terraform/language/modules/develop/providers
- https://developer.hashicorp.com/terraform/language/modules/develop/composition
- https://developer.hashicorp.com/terraform/language/modules/develop/refactoring

## Quando criar um módulo

- Módulo é um contêiner de recursos usados juntos. Os `.tf` do diretório de trabalho formam o **módulo raiz**.
- Um bom módulo **eleva o nível de abstração**. A doc **não recomenda** módulos que sejam só um invólucro fino de um único tipo de recurso.
- Use módulos com moderação: abusar deles dificulta entender e manter a configuração.
- Mantenha a árvore de módulos **rasa, com só um nível de módulos filhos** (recomendação forte da página de composição).

## Estrutura padrão (módulo reutilizável)

Tudo é opcional, exceto o módulo raiz (arquivos `.tf` na raiz do repositório).

```text
.
├── README.md
├── LICENSE
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── nestedA/
│   │   ├── README.md
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── nestedB/
└── examples/
    ├── exampleA/main.tf
    └── exampleB/
```

- `main.tf`, `variables.tf` e `outputs.tf` são os nomes recomendados mesmo para um módulo mínimo, ainda que vazios.
- **README** na raiz e nos módulos aninhados: descreve o módulo; usos ficam em `examples/`. Não precisa documentar entradas e saídas (ferramentas geram).
- **LICENSE**: a doc recomenda sempre ter um arquivo de licença, mesmo que não seja open source.
- **Toda variável e output deve ter descrição de uma ou duas frases.**
- `modules/`: módulo aninhado com `README.md` é para uso externo; sem README é interno (orientação apenas consultiva). Módulos aninhados devem ser **compostos pelo chamador**, não chamar uns aos outros.
- `examples/`: blocos `module` nos exemplos usam o endereço de origem externo, não caminho relativo.
- Chamadas a módulos aninhados usam caminho relativo, como `./modules/consul-cluster`.

## Providers em módulos

- Provider só é configurado no **módulo raiz**. Um módulo feito para ser chamado por outros **não deve conter blocos `provider`** (isso o torna incompatível com `for_each`, `count` e `depends_on`).
- O módulo declara o que precisa em `required_providers`; em módulo compartilhado, restrinja **só a versão mínima** com `>=`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 2.7.0"
    }
  }
}
```

- Herança implícita: a doc recomenda quando uma configuração por provider basta. Só a configuração do provider é herdada, não source nem versão.
- Provider com `alias` **nunca** é herdado: passe com o argumento `providers` do bloco `module` e declare `configuration_aliases = [ aws.alternate ]` no módulo filho.

## Composição

O módulo recebe suas dependências do módulo raiz (inversão de dependência):

```hcl
module "network" {
  source = "./modules/aws-network"

  base_cidr_block = "10.0.0.0/8"
}

module "consul_cluster" {
  source = "./modules/aws-consul-cluster"

  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.subnet_ids
}
```

- Prefira módulos pequenos que recebem dependências como entrada.
- Para criação condicional de um objeto, a doc recomenda receber o objeto como variável (`type = object({...})` só com os atributos necessários) em vez de criar dentro do módulo.
- Valide suposições com `precondition` (ver `terraform-testing`).
- Módulos só de dados (leem infraestrutura existente) valem apenas quando elevam a abstração.

## Refatorar sem destruir: `moved`

Mudar o endereço de um recurso ou módulo, por padrão, destrói e recria. O bloco `moved` evita isso (a doc exige Terraform 1.1+ para módulos):

```hcl
moved {
  from = aws_instance.a
  to   = aws_instance.b
}
```

Casos cobertos na doc: renomear recurso, habilitar `count`/`for_each` (`to = aws_instance.a["small"]`), renomear chamada de módulo (`module.a` → `module.b`), dividir um módulo.
- **Remover um `moved` é mudança que quebra.** A doc recomenda fortemente **manter os blocos `moved` históricos**; em movimentos repetidos, encadeie (a→b, b→c).
- Não dá para mover recurso gerenciado para dentro de um bloco `data`.

## Fixar a versão da origem

Fontes: https://developer.hashicorp.com/terraform/language/block/module e https://developer.hashicorp.com/terraform/language/modules/configuration

- Registry: use `version` (só funciona com origem de registry, não com caminho local).
- Git: `?ref=<tag ou SHA>`; subdiretório com `//`. Com `depth=1`, o `ref` precisa ser branch ou tag.
- Mudou `source` ou `version`: rode `terraform init` (`-upgrade` busca a versão mais nova permitida).

## Remover um módulo sem destruir (1.7+)

`removed { from = module.nome  lifecycle { destroy = false } }` (ver `terraform-resources`).

## count, for_each e providers

- `count`, `for_each` e `depends_on` funcionam em bloco `module`, desde que o módulo não tenha bloco `provider`.
- Instâncias de um mesmo bloco não recebem providers diferentes: use um bloco por região ou conta.
- Só remova um bloco `provider` depois de destruir os recursos que ele gerencia; senão o `plan` falha.

## Publicar no registry

Fonte: https://developer.hashicorp.com/terraform/registry/modules/publish . Repositório público no GitHub chamado `terraform-<PROVIDER>-<NOME>`, com descrição de uma frase e ao menos uma tag semver (`x.y.z` ou `vx.y.z`). Tags fora desse formato são ignoradas. Nova versão é uma nova tag.
