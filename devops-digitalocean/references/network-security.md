# Rede e segurança: VPC, firewalls, NAT

Fontes (lidas em 07/12/2026): https://docs.digitalocean.com/products/networking/vpc/concepts/best-practices/ , .../vpc/concepts/plan-your-network/ , .../vpc/details/features/ , .../vpc/details/limits/ , .../firewalls/ (details/features, details/limits, how-to/configure-rules, concepts/organization).

## VPC

- VPC não é alcançável da internet nem de outras VPCs; o tráfego nela **não conta na banda**.
- **Um VPC por ambiente** (dev, staging, produção) é a recomendação; também um por cliente para isolar tenants.
- **Planeje o CIDR antes**: tamanhos de /28 a /16, definido na criação, **não pode ser redimensionado** (para crescer, crie outro VPC e migre). Dimensione para o que se espera, com folga se há automação que cria e remove recursos.
- Use faixas RFC 1918 (10/8, 172.16/12, 192.168/16). A DigitalOcean reserva 10.244.0.0/16, 10.245.0.0/16, 10.246.0.0/24 e 10.229.0.0/16 em todas as regiões, mais uma faixa por região (ex.: NYC3 10.17.0.0/16); peering é bloqueado se houver sobreposição. Faixas não podem se sobrepor a outras redes da conta.
- Limites: um VPC não cruza regiões; até 10.000 recursos por VPC; recurso não pode estar em mais de um VPC. **Load balancer e Kubernetes não migram entre VPCs**; Droplet migra por snapshot; banco migra nativamente. (A página de planejamento cita um exemplo de 65.534 recursos, que contradiz esse limite: vale o da página de limites.)
- Provider: `digitalocean_vpc` (`name`, `region`, `ip_range`).

## Firewalls (cloud firewall)

- Stateful, sem custo adicional, **nega tudo que não tem regra de permissão**. Desde 04/08/2026 as regras têm ação allow ou deny; **deny vence allow**, inclusive entre firewalls diferentes no mesmo Droplet. Vários firewalls no mesmo Droplet têm as regras combinadas.
- Limites: 10 Droplets e 5 tags por firewall; **50 regras** (entrada + saída, deny conta); **não se aplica a load balancers**; sem logs de tráfego; regra de allow só com ICMP, TCP ou UDP (protocolo `all` só em deny); regras não casam cabeçalhos HTTP.
- Recomendações de organização: **um firewall por papel** (a página exemplifica `webserver-fw`, `management-fw`, `database-fw`), **aplicado por tag** para que Droplets novos herdem as regras; sufixo `-fw` no nome.
- Cuidado com SSH: restrinja o SSH a origens confiáveis (a página de VPC cita o IP do escritório ou de casa) em vez de `0.0.0.0/0`. O exemplo da página de Droplet de produção usa `0.0.0.0/0` na porta 22: é só ponto de partida.
- Audite serviços expostos (`sudo netstat -plunt`; endereço 0.0.0.0 significa escutando em todas as interfaces).
- Provider: `digitalocean_firewall` (`tags` máx. 5, `droplet_ids` máx. 10, `inbound_rule`, `outbound_rule`); detalhes em `terraform-digitalocean/references/network.md`. Cada regra do provider aceita `action` (`allow` ou `deny`, padrão `allow`).

## NAT Gateway (saída para a internet)

- A página de boas práticas manda usar o **NAT Gateway gerenciado**, em vez de configurar Droplet à mão, e testar em dev antes de produção. Droplets atrás dele devem usar o **resolvedor DNS local do VPC**.
- Serve para saída; não aceita entrada (não serve para SSH).
- Recurso `digitalocean_vpc_nat_gateway` existe no provider, mas a página dele diz que está em **Private Preview**; as páginas de features e limites se contradizem sobre `default_gateway` (a de limites diz que não está implementado). Confirme antes de usar.

## Acesso administrativo

Droplets sem IP público + **bastion** com SSH restrito (ver `architecture.md`). Chaves SSH, e senha pode ser desativada quando as chaves estiverem em uso.
