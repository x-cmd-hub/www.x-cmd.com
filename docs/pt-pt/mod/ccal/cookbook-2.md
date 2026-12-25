---
url: /pt-pt/mod/ccal/cookbook-2.md
---

# Sobre os dias da semana

O `x ccal` oferece várias convenções de nomenclatura para os dias da semana, para atender aos hábitos de cada utilizador. (Do ponto de vista do autor, implementar isso foi puramente por diversão~)

Já desde o período pré-Qin, a China usava um ciclo de sete dias, distinguindo esses sete dias pelos sete corpos celestes (os Sete Luminares: Sol, Lua, Marte, Mercúrio, Júpiter, Vênus e Saturno). Essa tradição continua preservada no Japão e na Coreia até hoje, com os nomes Sol, Lua, Fogo, Água, Madeira, Ouro e Terra. Na antiguidade, a ordem desses corpos celestes pode ter sido outra, mas todos tinham em comum a característica de colocar o Sol em primeiro lugar.

No fim da dinastia Qing e no início da República, os chineses passaram a adotar gradualmente "xingqi" (o termo combina 'planeta' com 'ciclo', o que indica a sua origem) junto com números, ou "libai" como nomes. No entanto, por mais que se simplifique, o sétimo dia nunca é chamado de "xingqi qi" ou "libai qi", e sim de "xingqi ri/tian" (domingo/céu) ou "libai ri" (domingo). Se os computadores tivessem sido inventados 50 anos antes, talvez existissem termos como "xingqi ling" ou "libai ling" (o 0 se assemelha ao ideograma de sol/dia, o que é bastante filosófico).

O chinês também tem o termo "zhou", no qual, nesse contexto, o conceito de corpos celestes se apaga e se enfatiza mais a natureza do ciclo.

No `x ccal`, tu podes definir livremente nomes diferentes para os dias da semana:

```bash
x ccal --cfg wdtitle=yao     # Usa os nomes dos Sete Luminares, ainda preservados no Japão e na Coreia
x ccal --cfg wdtitle=xingqi  # Usa xingqi ri...xingqi liu (domingo...sábado)
x ccal --cfg wdtitle=zhou    # Usa zhou ri...zhou liu (domingo...sábado)
x ccal --cfg wdtitle=libai   # Usa libai ri...libai liu (domingo...sábado)

x ccal init # Modifica o atributo wdtitle na interface interativa
```

![ccal_cfg](/pt-pt/image/mod/ccal.1_6.webp)

[Referência](https://zh-classical.wikipedia.org/wiki/%E6%98%9F%E6%9C%9F)

## O primeiro dia da semana

Como programador, pessoalmente prefiro o esquema que começa em `Day (0)`, então o [`x ccal`](/pt-pt/mod/ccal.md) usa o domingo como o primeiro dia da semana por defeito. É claro que os utilizadores podem ajustar isso conforme as suas necessidades.

Organizações e culturas diferentes têm considerações diferentes sobre isso. Por exemplo, no padrão de data e hora ISO 8601, o primeiro dia da [semana padrão](https://en.wikipedia.org/wiki/ISO_8601#Week_dates) é a segunda-feira.

Por isso, oferecemos opções de configuração flexíveis:

```bash
x ccal --cfg wdstart=0    # Começa no domingo, o padrão
x ccal --cfg wdstart=1    # Começa na segunda-feira
x ccal --cfg wdstart=2    # Começa na terça-feira

x ccal init # Modifica o atributo de início na interface interativa
```

Com isso encerramos a introdução técnica e a filosofia de design a respeito dos dias da semana e das datas no [`x ccal`](/pt-pt/mod/ccal.md).

## Divagação: o ciclo de dez dias, do culto ao Sol ao abate dos sóis

Como mencionado acima, o ciclo semanal sempre coloca o Sol em primeiro lugar. Do ponto de vista astronômico moderno, isso acontece porque estamos no sistema solar, centralizado no Sol. Mas um motivo mais profundo está enraizado no antigo culto solar da humanidade.

Na verdade, além do ciclo de sete dias, existe também o antigo costume do ciclo de dez dias. Esse costume ainda é preservado até hoje: por exemplo, costuma-se dividir o mês em três "xun", com dez dias (ou aproximadamente dez) formando um "xun". Se tu observares a estrutura do ideograma "xun", ela também contém o ideograma "ri" (sol/dia). Recuando até a escrita em ossos de oráculo, ele é uma cruz (shi zi) somada a uma forma de arco cíclico (ri), ilustrando perfeitamente a ideia de ciclo.

A história mais famosa e interessante do ciclo de dez dias é, sem dúvida, a de Hou Yi abatendo os sóis. Ouvi essa história pela primeira vez aos 7 anos de idade ("Cinco Mil Anos de Cultura"). A história conta que o Emperador Celestial tinha dez filhos-sol; originalmente, cada sol ficava de serviço por um dia (talvez a origem do termo "zhi ri", que significa 'de serviço no dia'), enquanto os outros nove descansavam numa árvore (talvez parecido com a Árvore do Mundo no sistema de Odin da mitologia nórdica). Mas um dia, os dez sóis de repente saltaram para o céu para brincar, e o clima ficou imediatamente escaldante e seco, causando uma grande catástrofe para a humanidade. Os humanos ficaram indefesos (para as sociedades agrícolas antigas, isso era sem dúvida um golpe fatal — daí os registos de magas que se expunham ao sol para pedir chuva; esse tipo de ritual de sacrifício me marcou profundamente, francamente, o livro "Clássico das Montanhas e dos Mares" não é muito apropriado para crianças).

Nesse momento, um ser celeste chamado Hou Yi deu um passo à frente, com um arco divino nas mãos, e abateu os sóis um a um. Talvez porque tenha atirado com entusiasmo demais, felizmente alguém o lembrou, e no fim sobrou um sol. Desde então, o sol sobrevivente foi obediente para o trabalho, passando de `on duty one day, rest nine` para `no rest all year`.

O Emperador Celestial ficou furioso e, como punição, rebaixou Hou Yi e a sua esposa Chang'e a-mortais, negando-lhes a vida eterna. Chang'e, em pesquisa da vida eterna, exagerou na dose do remédio e fugiu para a lua. Hou Yi foi depois traído pelo seu aprendiz e morreu por uma flecha escondida. (Talvez essa história queira nos dizer que por trás do sucesso... sempre há perigos ocultos?)

Mais tarde, quando li sobre a história das dinastias Xia e Shang, especificamente sobre Taikang perdendo o seu estado e Shaokang restaurando-o, descobri que Hou Yi era na verdade "Hou" (que significa líder) e "Yi" (o próprio nome dele) e, como líder do clã Youqiong, expulsou Taikang e derrubou o regime Xia. Esse é o "abate dos sóis" histórico. E mais tarde, ao ler sobre Hou Yi ser assassinado e usurpado pelo seu subordinado Han Zhuo, lembrei de imediato do aprendiz que o feriu com a flecha escondida no mito.

Ainda mais tarde, ao ler sobre o rei Wu Yi de Shang atirando ao céu, e sobre as reformas do fim de Shang, como simplificar gradualmente os rituais sacrificiales, nomear oficiais menores, adotar a primogenitura, marginalizar nobres e sacerdotes e monopolizar a adivinhação por ossos de oráculo para centralizar ainda mais o poder, eu conseguia ver vagamente nelas a sombra do "culto aos dez sóis evoluindo gradualmente para um sol no céu".

## Artefactos materializados: a Árvore Sagrada de Bronze de Sanxingdui

No que diz respeito a artefactos arqueológicos, é preciso mencionar a Árvore Sagrada de Bronze de Sanxingdui. Graças aos quase dez anos de trabalho de restauração dos arqueólogos, podemos ver de novo como os conceitos do culto de dez dias e de estar de serviço foram materializados na antiguidade — a nossa geração viu muitos objetos antigos que nem mesmo Sima Qian chegou a ver.

Além disso, Sanxingdui não é uma civilização alienígena, nem é a civilização egípcia antiga. A teoria da "Origem Oriental de Sanxingdui" conta com evidências arqueológicas relativamente suficientes. Do ponto de vista arqueológico, isso também parece ter relação com a conquista de Sanwei (San Miao, Chi You) pela tribo do Imperador Amarelo. Vou acrescentar materiais relevantes mais tarde.

A árvore sagrada na imagem acima tem apenas nove sóis; a "posição central" no topo da árvore está vazia — Sanxingdui tem vários fossos funerários, e uma infinidade de artefactos divinos foram deliberadamente danificados e enterrados (como uma forma de repressão). Talvez nunca possam ser totalmente restaurados — ou talvez o décimo sol esteja no céu. (É como certas pagodes de sete andares que têm apenas cinco: um no céu, um no chão, dependendo principalmente da imaginação abstrata e da sublimação~)
