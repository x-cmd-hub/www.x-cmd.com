---
url: /pt-br/mod/tping/cookbook-2.md
---
# O servidor na nuvem não responde ao ping? Aculpe a "revolta das câmeras" de 2016

Você liga um servidor na nuvem, o SSH funciona, o Nginx está servindo tráfego tranquilamente e, por hábito, dispara um ping — nada. Primeiro impulso: a máquina está quebrada? Você abre um chamado, mexe no security group, cutuca o firewall e, depois de correr a pilha inteira, finalmente percebe: **os provedores de nuvem bloqueiam o ICMP por padrão. Seu ping nunca passaria.**

Na política de segurança padrão de quase todo provedor de nuvem, o ICMP de entrada está desligado. E o motivo remonta a um único desastre global da internet, iniciado por webcams.

## O dia em que as câmeras derrubaram a internet

Em outubro de 2016, a Dyn — um grande provedor de DNS dos EUA — sofreu um ataque DDoS recorde que tirou do ar o Twitter, o GitHub, o Reddit, a Netflix e uma longa lista de outros. A origem do ataque não era uma botnet de servidores. Eram dezenas de milhões de câmeras conectadas à internet, espalhadas pelo globo, infectadas por um malware chamado Mirai, que "se rebelaram" em conjunto e lançaram uma maré de tráfego ICMP e UDP contra a Dyn, afogando completamente o serviço de DNS.

Logo depois, a AWS, a Alibaba Cloud e a Tencent Cloud fizeram a mesma escolha: **incluir "bloquear o ICMP de entrada" na política de segurança padrão.**

## Alcançabilidade ICMP ≠ alcançabilidade de serviço

O `ping` viaja sobre ICMP. Quando o provedor de nuvem bloqueia o ICMP de entrada, todo ping é descartado — não porque seu servidor esteja fora do ar, mas porque o próprio protocolo de sondagem foi interceptado.

Mas mesmo que o ICMP não fosse bloqueado, o `ping` não é uma forma confiável de sondar um servidor de serviço em primeiro lugar. O ICMP tem a menor prioridade na pilha de rede — os roteadores o descartam primeiro quando estão congestionados. Ou seja, uma falha no ping não significa que seu serviço está fora do ar, e um ping bem-sucedido prova apenas que a camada de rede está acessível. Não diz nada sobre a camada de serviço.

Existe apenas um critério confiável: **uma conexão TCP realmente pode ser estabelecida?** Tente um handshake contra a 22 (SSH), a 80 (HTTP), a 443 (HTTPS), a 3306 (MySQL). Só quando esses handshakes são concluídos sem erros é que você pode ter certeza de que a porta está em escuta e o serviço respondendo.

É exatamente isso que o `x tping` faz. Ele usa TCP para fazer o handshake na porta de destino e mede a latência do handshake da porta de serviço real — sem instalar nmap, sem precisar do Wireshark.

## Leia o estado real do servidor via TCP

* **Verificação de vida de um servidor novo**: você acabou de comprar uma instância na nuvem, o SSH funciona, mas o ping não — é inquietante. Rode `x tping --bar my-server.com:22` e o gráfico de barras mostra a latência do handshake da porta SSH em tempo real. Observe as barras verdes pulsando e você sabe: *a máquina está viva, o ICMP só foi bloqueado.*
* **Comparação de latência entre vários nós**: seu serviço roda em Tóquio e Frankfurt. Qual está mais perto? Rode `x tping --bar node-tokyo.com:443` versus `x tping --bar node-frankfurt.com:443`, alinhe os gráficos de barras e o nó mais rápido salta aos olhos na hora.
* **Observação da estabilidade a longo prazo**: você suspeita que uma porta dá timeout de forma intermitente e quer capturar a distribuição de latência em uma janela de tempo. Rode `x tping --heatmap my-server.com:443` — o mapa de calor expõe a oscilação da latência, mostrando exatamente em quais segundos houve jitter e por quanto tempo.

---

Provedores de nuvem bloqueando ICMP é um fato consumado, mas isso não tira de você a capacidade de sondar a rede. Na próxima vez que o ping falhar, não pule direto para "o servidor está morto" — tente `x tping <host>:<port>` e sinta a porta real do serviço via TCP.
