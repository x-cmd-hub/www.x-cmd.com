---
url: /pt-pt/mod/tping/cookbook-2.md
---
# O servidor na nuvem não responde ao ping? Aculpe a "revolta das câmaras" de 2016

Tu ligas um servidor na nuvem, o SSH funciona, o Nginx está a servir tráfego tranquilamente e, por hábito, dispara um ping — nada. Primeiro impulso: a máquina está quebrada? Tu abres um chamado, mexes no security group, cutuca o firewall e, depois de correr a pilha inteira, finalmente percebe: **os providers de nuvem bloqueiam o ICMP por defeito. O teu ping nunca passaria.**

Na política de segurança padrão de quase todo provider de nuvem, o ICMP de entrada está desligado. E o motivo remonta a um único desastre global da internet, iniciado por webcams.

## O dia em que as câmaras derrubaram a internet

Em outubro de 2016, a Dyn — um grande provider de DNS dos EUA — sofreu um ataque DDoS recorde que tirou do ar o Twitter, o GitHub, o Reddit, a Netflix e uma longa lista de outros. A origem do ataque não era uma botnet de servidores. Eram dezenas de milhões de câmaras conectadas à internet, espalhadas pelo globo, infectadas por um malware chamado Mirai, que "se rebelaram" em conjunto e lançaram uma maré de tráfego ICMP e UDP contra a Dyn, afogando completamente o serviço de DNS.

Logo depois, a AWS, a Alibaba Cloud e a Tencent Cloud fizeram a mesma escolha: **incluir "bloquear o ICMP de entrada" na política de segurança padrão.**

## Alcançabilidade ICMP ≠ alcançabilidade de serviço

O `ping` viaja sobre ICMP. Quando o provider de nuvem bloqueia o ICMP de entrada, todo ping é descartado — não porque o teu servidor esteja fora do ar, mas porque o próprio protocolo de sondagem foi interceptado.

Mas mesmo que o ICMP não fosse bloqueado, o `ping` não é uma forma fiável de sondar um servidor de serviço em primeiro lugar. O ICMP tem a menor prioridade na pilha de rede — os routers o descartam primeiro quando estão congestionados. Ou seja, uma falha no ping não significa que o teu serviço está fora do ar, e um ping bem-sucedido prova apenas que a camada de rede está acessível. Não diz nada sobre a camada de serviço.

Existe apenas um critério fiável: **uma ligação TCP realmente pode ser estabelecida?** Tenta um handshake contra a 22 (SSH), a 80 (HTTP), a 443 (HTTPS), a 3306 (MySQL). Só quando esses handshakes são concluídos sem erros é que tu podes ter certeza de que a porta está em escuta e o serviço respondendo.

É exatamente isso que o `x tping` faz. Ele usa TCP para fazer o handshake na porta de destino e mede a latência do handshake da porta de serviço real — sem instalar nmap, sem precisar do Wireshark.

## Lê o estado real do servidor via TCP

* **Verificação de vida de um servidor novo**: tu acabaste de comprar uma instância na nuvem, o SSH funciona, mas o ping não — é inquietante. Executa `x tping --bar my-server.com:22` e o gráfico de barras mostra a latência do handshake da porta SSH em tempo real. Observa as barras verdes pulsando e tu sabes: *a máquina está viva, o ICMP só foi bloqueado.*
* **Comparação de latência entre vários nós**: o teu serviço executa em Tóquio e Frankfurt. Qual está mais perto? Executa `x tping --bar node-tokyo.com:443` versus `x tping --bar node-frankfurt.com:443`, alinhe os gráficos de barras e o nó mais rápido salta aos olhos na hora.
* **Observação da estabilidade a longo prazo**: tu suspeitas que uma porta dá timeout de forma intermitente e queres capturar a distribuição de latência numa janela de tempo. Executa `x tping --heatmap my-server.com:443` — o mapa de calor expõe a oscilação da latência, mostrando exatamente em quais segundos houve jitter e por quanto tempo.

---

Providers de nuvem bloqueando ICMP é um facto consumado, mas isso não tira de ti a capacidade de sondar a rede. Na próxima vez que o ping falhar, não salta direto para "o servidor está morto" — tenta `x tping <host>:<port>` e sinta a porta real do serviço via TCP.
