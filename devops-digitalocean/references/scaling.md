# Escalar a aplicação: vertical × horizontal

Fontes: https://docs.digitalocean.com/products/droplets/how-to/resize/ , .../how-to/use-autoscale-pools/ , .../concepts/autoscale-pools/ , https://docs.digitalocean.com/products/networking/load-balancers/ (features, limits, how-to/scale, concepts/best-practices). Páginas lidas em 07/12/2026.

## Vertical: resize de Droplet

- Muda CPU e RAM e, opcionalmente, disco. Droplet GPU não pode ser redimensionado.
- Disco **não diminui**. Com "manter o armazenamento fixo" só CPU e RAM mudam e dá para reduzir depois; sem isso o aumento de disco é permanente. Planos v5 e planos "bundled" não se misturam.
- Há **downtime**: a página manda considerar cerca de 1 minuto por GB de disco usado; pode haver downtime mesmo sem mudar disco. Recomenda **snapshot antes** ("strongly recommends").
- Para armazenamento flexível, use volumes.

Inferência desta skill (não é texto da página): mudar `size` num `digitalocean_droplet` equivale a um resize; avise o usuário do downtime ao ver a mudança no `plan`.

## Horizontal: Droplet Autoscale Pool + Load Balancer

Recurso: `digitalocean_droplet_autoscale` (exemplo em `terraform-examples.md`).

- Dois modos: **autoscale** (tamanho mínimo e máximo, utilização alvo de CPU e/ou memória, cooldown) ou **tamanho fixo**.
- Fórmula do pool: teto de (nº de Droplets × utilização atual ÷ utilização alvo); com várias métricas vale o maior resultado. Exemplo da página: 2 Droplets, CPU 95%, alvo 80% → 3.
- **Cooldown** deve ser pelo menos o tempo de boot de um Droplet. Pool de tamanho fixo tem cooldown fixo de 10 minutos.
- Scale-down remove o Droplet criado mais recentemente; envia evento de shutdown e espera 60 s antes de destruir.
- Droplets do pool são **efêmeros**: mudança manual não persiste. Persistente só na configuração do template.
- A aplicação precisa **subir sozinha no boot** (imagem customizada com systemd ou `user_data`).
- Chaves SSH são obrigatórias no template. **Use tags** (a página "recomenda fortemente"): com elas o load balancer e os firewalls pegam o pool inteiro automaticamente.
- Métricas de CPU/memória exigem o agente (`with_droplet_agent = true`).
- Atualizar a configuração cria Droplets novos antes de destruir os antigos; o pool pode ter o dobro de Droplets e passar do máximo por um tempo.
- Imagem por slug (ex. `ubuntu-24-04-x64`): cada novo Droplet pega a versão mais recente (Droplets diferentes podem ter versões diferentes). Para imagens idênticas, use snapshot ou imagem customizada.
- A página recomenda planos de CPU dedicada para carga intensiva de CPU (Droplets compartilhados sofrem "steal time").

## Load Balancer

Recurso: `digitalocean_loadbalancer` (argumentos em `terraform-digitalocean/references/network.md`).

- Só Droplets que passam no health check recebem tráfego; Droplet novo começa DOWN até passar.
- Backend **por tag** (sem limite de tamanho, uma tag por LB, avaliada em tempo de execução) ou por ID (até 10 Droplets). A página recomenda tags para escalar.
- Backends falam com o LB pela VPC. O LB entra na VPC padrão da região e **não muda de VPC depois**; para outra VPC, `vpc_uuid` na criação.
- IPs de backend são dinâmicos: **não use em regras de firewall**. **Cloud firewall não se aplica a load balancer**; o LB tem firewall próprio (regras por IP/CIDR).
- Dois nós ou mais recomendados para alta disponibilidade (página de criação).
- Escalar o LB: cada nó adiciona até 10.000 requisições/s, 10.000 conexões simultâneas e 250 novas conexões SSL/s (50 para RSA 4096). Até 200 nós; redimensionar no máximo 1 vez por minuto. LB global não escala.
- Melhores práticas da página: HTTP/2 para a maioria das cargas de produção; monitorar os backends; escalar o LB quando se aproximar dos limites.
- HTTPS: terminação no LB (certificado Let's Encrypt gerenciado, renovado a cada 60 dias, exige DNS na DigitalOcean; ou certificado próprio) ou passthrough (todos os backends com o mesmo certificado; sticky sessions não funcionam em 443→443).
- Preço (página de preços): LB regional HTTP US$ 12/mês por nó; LB regional de rede US$ 15/mês por nó; Let's Encrypt grátis.

## Como escolher (resumo fiel às páginas)

| Situação | O que a documentação oferece |
|---|---|
| Precisa de mais CPU/RAM num servidor só | resize (downtime; disco não diminui) |
| Carga variável, várias instâncias | autoscale pool com tag + LB por `droplet_tag` |
| Carga estável | Droplets fixos com tag atrás do LB, ou autoscale de tamanho fixo |
| Mais conexões no LB | mais nós no LB |

A documentação não define limiares universais de CPU para o autoscale: os exemplos usam 0,5 (50%) na API e 80% na página de conceitos. Pergunte ao usuário ou use um valor de exemplo declarando que é exemplo.
