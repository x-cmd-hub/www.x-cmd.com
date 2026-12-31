---
url: /pt-br/mod/dns/cookbook-2.md
---

# Páginas lentas? Defina este "IP rejeitado" como o seu DNS e veja o first paint voar

Você clica num link, o navegador fica três segundos girando, mais dois de tela em branco e o conteúdo vai aparecendo aos poucos. Meu primeiro pensamento foi que o Wi-Fi estava falhando, então reiniciei o roteador. Meu segundo pensamento foi que o meu plano de banda larga não estava dando conta e quase fiz upgrade. Aí rodei um comando rápido no terminal e percebi que o problema não era nada disso — o DNS do meu computador, desde o dia em que eu o comprei, sempre tinha sido o servidor padrão que o meu provedor me empurrou.

**O DNS padrão que o seu provedor te dá não foi feito para ser rápido. Foi feito para "resolver, e pronto."**

## O IP que o mundo inteiro rejeitou virou acelerador de rede

Enquanto investigava isso, notei algo bem interessante.

1.1.1.1 — quatro uns, o endereço mais memorável da internet. Mas justamente por ser tão memorável, muitíssimos fabricantes de dispositivos e autores de tutoriais o usaram como placeholder na documentação. Durante décadas, todo tipo de tráfego perdido do mundo inteiro foi bater nesse IP. Em 1º de abril de 2018, a Cloudflare anunciou que transformaria essa "batata quente" em um DNS público, com a promessa de nunca registrar IPs e nunca vender dados.

**O que realmente me impressionou nessa história não foi a esperteza da Cloudflare — foi perceber que o DNS que eu usava havia anos talvez fosse bem mais lento que o 1.1.1.1.**

## O tempo que o DNS do seu provedor rouba de você

Quando fui entender como o DNS realmente funciona, achei que o problema era pior do que eu imaginava.

Uma consulta de DNS é o primeiro passo de toda requisição web. Antes de carregar qualquer coisa, o navegador precisa traduzir o nome do domínio em um endereço IP — se essa etapa custar 200 milissegundos a mais, a sua banda larga rápida e o seu roteador caro não importam em nada. E a latência do DNS padrão do seu provedor costuma ser de 5 a 10 vezes maior que a das opções públicas.

Mas não é só lentidão. existem problemas ainda mais chatos:

* **Sequestrado para páginas de anúncio**: o DNS do seu provedor às vezes "educadamente" redireciona domínios inexistentes para a página de busca dele. Sempre que eu via aqueles anúncios pop-up, meu primeiro pensamento era "esse site tem anúncio demais" — nunca me passou pela cabeça que o problema era o DNS.
* **Trocar o DNS e não acontecer nada**: uma vez segui um tutorial da internet para trocar meu DNS, mas, ao abrir uma página depois, nada mudou. Achei que era inútil e voltei tudo em silêncio. Só mais tarde descobri que não era inútil — o cache de DNS local continuava servindo os resultados antigos. Eu tinha pulado uma etapa.

## De "vasculhar as configurações do sistema" para "um comando"

Quanto é inconveniente mudar o DNS manualmente? No macOS, o caminho é: Ajustes do Sistema → Rede → Wi-Fi → Detalhes → DNS → clicar no mais → digitar o IP → OK → Aplicar. Sete passos. No Windows é pior ainda. E não acaba aí — ainda falta procurar "como limpar o cache de DNS".

Então eu construí o `x dns`, que comprime tudo isso em quatro comandos:

* **Veja o que você tem**: `x dns current` — descubra de relance qual servidor de DNS você está usando.
* **Compare suas opções**: `x dns ls` — lista Alibaba, Cloudflare, Google, DNSPod e outros, cada um com a latência local medida.
* **Troca em um clique**: `x dns set` — escolha a opção de menor latência e aperte Enter. Funciona igual no macOS, no Linux e no Windows, com o mesmo comando.
* **Efeito imediato**: `x dns refresh` — limpa o cache de DNS local. Foi por isso que a minha troca de DNS anterior parecia não fazer nada — eu tinha mudado só a configuração, sem limpar o cache.

---

O primeiro quilômetro da velocidade da sua rede não deveria ficar refém de um servidor DNS de provedor que você nem conhece. Trocar de DNS é uma daquelas tarefas "eu sei que deveria fazer, mas vou empurrando" — quatro comandos dão conta disso. Abra o terminal, rode `x dns current` — aposto que, assim que você vir o resultado, vai querer trocar.
