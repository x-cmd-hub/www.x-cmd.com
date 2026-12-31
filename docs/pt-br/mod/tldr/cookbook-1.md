---
url: /pt-br/mod/tldr/cookbook-1.md
---

# x tldr - Sua cola da linha de comando

Diga adeus às páginas `man` secas e aos documentos de ajuda enormes! O `x tldr` é como a sua cola pessoal da linha de comando, oferecendo exemplos de uso de comandos concisos e claros. É como um mentor experiente, que te orienta rapidamente a concluir tarefas quando você precisa.

## Exploração interativa: um comando para abrir o mundo dos comandos

Com apenas um simples comando `x tldr`, você abre um aplicativo interativo para navegar e buscar com facilidade exemplos de uso de vários comandos. Chega de garimpar documentos enormes — encontre rápido o conhecimento de que precisa, como folheando livros numa biblioteca!

```sh
x tldr
```

![x tldr](/pt-br/image/mod/tldr.1_1.webp)

Melhor ainda, o `x tldr` integra a poderosa ferramenta de busca difusa `fzf`! Com o comando `x tldr --fz`, você digita palavras-chave e encontra rapidamente os exemplos de comando que quer, como se estivesse jogando. Diga adeus à correspondência exata trabalhosa — a busca difusa dobra a eficiência!

![x tldr --fz](/pt-br/image/mod/tldr.1_2.en.webp)

::: tip Visão geral dos recursos interativos
O `x tldr --fz` tem vários recursos interativos práticos:
:::

::::ul
:::li **Troca de sistema**: pressione `Ctrl-a` para alternar rapidamente entre mostrar todos os comandos do sistema ou apenas os comandos do seu sistema atual, atendendo às diferentes necessidades de consulta por plataforma.
:::
:::li **Troca de visualização**: com `<TAB>` ou `Ctrl-s`, você alterna entre três modos de visualização — linha única compacta, informações principais e lista completa — para encontrar o estilo de navegação que melhor combina com você.
:::
:::li **Personalização do layout**: `Ctrl-r` deixa você alternar livremente o layout da janela de prévia (oculta/embaixo/à direita), enquanto `Ctrl-w` controla se o conteúdo da prévia quebra em linhas, criando uma experiência personalizada.
:::
:::li **Prévia em tempo real**: o painel à direita exibe o conteúdo tldr em tempo real do comando selecionado, permitindo pré-visualizar o uso sem sair da interface atual e depois pressionar Enter para ver os detalhes.
:::
::::

- **x tldr**

  Desde a v0.6.5, o `x tldr` integra os módulos do x-cmd e os documentos TLDR mantidos pela própria equipe, permitindo que os usuários obtenham conteúdo de várias fontes ao mesmo tempo por meio de palavras-chave.

- **Otimização para a região da China: dados do tldr hospedados no Gitee**

  Como as fontes de dados do tldr ficam hospedadas no GitHub, o acesso pode ser restringido na China. A equipe do x-cmd comprimiu e empacotou os dados por idioma usando xz e os hospedou no Gitee, melhorando muito a velocidade de download e a experiência dos usuários locais.


## Prática: domine facilmente os comandos do Git

Suponha que você queira aprender rapidamente os comandos do `git`, basta digitar:

```sh
x tldr git
```

![x tldr git](/pt-br/image/mod/tldr.1_3.en.webp)

Simples, certo? Se você precisar de exemplos mais específicos, como `git clone`, basta digitar:

```sh
x tldr git clone
```

![x tldr git clone](/pt-br/image/mod/tldr.1_4.en.webp)

Veja na hora exemplos de uso de `git clone` concisos e claros para ajudar você a começar rapidamente!

## Personalize seu idioma: fale chinês, mais conveniente!

O `x tldr` suporta vários idiomas! Quer usar o chinês? Sem problema! Use os códigos `zh` (chinês simplificado) ou `zh_TW` (chinês tradicional) para definir seu idioma preferido:

```sh
x tldr --lang zh
```

::: tip
Quer saber quais idiomas são suportados? Basta digitar `x tldr --lang` para ver a lista completa!
:::

## Fique atualizado: domine sempre as dicas de comandos mais recentes

O mundo da linha de comando evolui todos os dias, e o `x tldr` também é atualizado regularmente. Use o comando `x tldr --update` para garantir que você sempre tenha os exemplos de comandos mais recentes, permanecendo na vanguarda da tecnologia!

```sh
x tldr --update
```
