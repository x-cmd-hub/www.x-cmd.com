---
url: /pt-pt/mod/dns/cookbook-2.md
---

# Páginas lentas? Define este "IP rejeitado" como o teu DNS e vê o first paint voar

Tu clicas num link, o navegador fica três segundos girando, mais dois de ecrã em branco e o conteúdo vai aparecendo aos poucos. Meu primeiro pensamento foi que o Wi-Fi estava a falhar, então reiniciei o router. Meu segundo pensamento foi que o meu plano de banda larga não estava a dar conta e quase fiz upgrade. Aí executei um comando rápido no terminal e percebi que o problema não era nada disso — o DNS do meu computador, desde o dia em que eu o comprei, sempre tinha sido o servidor predefinido que o meu provider me empurrou.

**O DNS padrão que o teu provider dá-te não foi feito para ser rápido. Foi feito para "resolver, e pronto."**

## O IP que o mundo inteiro rejeitou virou acelerador de rede

Enquanto investigava isso, notei algo bem interessante.

1.1.1.1 — quatro uns, o endereço mais memorável da internet. Mas justamente por ser tão memorável, muitíssimos fabricantes de dispositivos e autores de tutoriais o usaram como placeholder na documentação. Durante décadas, todo tipo de tráfego perdido do mundo inteiro foi bater nesse IP. Em 1º de abril de 2018, a Cloudflare anunciou que transformaria essa "batata quente" num DNS público, com a promessa de nunca registar IPs e nunca vender dados.

**O que realmente me impressionou nessa história não foi a esperteza da Cloudflare — foi perceber que o DNS que eu usava havia anos talvez fosse bem mais lento do que o 1.1.1.1.**

## O tempo que o DNS do teu provider rouba de ti

Quando fui entender como o DNS realmente funciona, achei que o problema era pior do que eu imaginava.

Uma consulta de DNS é o primeiro passo de toda requisição web. Antes de carregar qualquer coisa, o navegador precisa de traduzir o nome do domínio num endereço IP — se essa etapa custar 200 milissegundos a mais, a tua banda larga rápida e o teu router caro não importam em nada. E a latência do DNS padrão do teu provider costuma ser de 5 a 10 vezes maior que a das opções públicas.

Mas não é só lentidão. existem problemas ainda mais chatos:

* **Sequestrado para páginas de anúncio**: o DNS do teu provider às vezes "educadamente" redireciona domínios inexistentes para a página de pesquisa dele. Sempre que eu via aqueles anúncios pop-up, meu primeiro pensamento era "esse site tem anúncio demais" — nunca me passou pela cabeça que o problema era o DNS.
* **Trocar o DNS e não acontecer nada**: uma vez segui um tutorial da internet para trocar meu DNS, mas, ao abrir uma página depois, nada mudou. Achei que era inútil e voltei tudo em silêncio. Só mais tarde descobri que não era inútil — a cache de DNS local continuava servindo os resultados antigos. Eu tinha pulado uma etapa.

## De "vasculhar as configurações do sistema" para "um comando"

Quanto é inconveniente mudar o DNS manualmente? No macOS, o caminho é: Ajustes do Sistema → Rede → Wi-Fi → Detalhes → DNS → clicar no mais → digitar o IP → OK → Aplicar. Sete passos. No Windows é pior ainda. E não acaba aí — ainda falta procurar "como limpar a cache de DNS".

Então eu construí o `x dns`, que comprime tudo isso em quatro comandos:

* **Vê o que tu tens**: `x dns current` — descobre de relance qual servidor de DNS tu estás a usar.
* **Compara as tuas opções**: `x dns ls` — lista Alibaba, Cloudflare, Google, DNSPod e outros, cada um com a latência local medida.
* **Troca num clique**: `x dns set` — escolhe a opção de menor latência e prime Enter. Funciona igual no macOS, no Linux e no Windows, com o mesmo comando.
* **Efeito imediato**: `x dns refresh` — limpa a cache de DNS local. Foi por isso que a minha troca de DNS anterior parecia não fazer nada — eu tinha mudado só a configuração, sem limpar a cache.

---

O primeiro quilômetro da velocidade da tua rede não deveria ficar refém de um servidor DNS de provider que tu nem conheces. Trocar de DNS é uma daquelas tarefas "eu sei que deveria fazer, mas vou empurrando" — quatro comandos dão conta disso. Abre o terminal, executa `x dns current` — aposto que, assim que tu vires o resultado, vai querer trocar.
