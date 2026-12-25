---
url: /pt-pt/mod/tldr/cookbook-1.md
---

# x tldr - a tua cola da linha de comandos

Diz adeus às páginas `man` secas e aos documentos de ajuda enormes! O `x tldr` é como a tua cola pessoal da linha de comandos, oferecendo exemplos de uso de comandos concisos e claros. É como um mentor experiente, que te orienta rapidamente a concluir tarefas quando tu precisas.

## Exploração interativa: um comando para abrir o mundo dos comandos

Com apenas um simples comando `x tldr`, tu abres uma aplicação interativa para navegar e procurar com facilidade exemplos de uso de vários comandos. Chega de garimpar documentos enormes — encontra rápido o conhecimento de que precisa, como folheando livros numa biblioteca!

```sh
x tldr
```

![x tldr](/pt-pt/image/mod/tldr.1_1.webp)

Melhor ainda, o `x tldr` integra a poderosa ferramenta de pesquisa difusa `fzf`! Com o comando `x tldr --fz`, tu digitas palavras-chave e encontra rapidamente os exemplos de comando que quer, como se estivesse jogando. Diz adeus à correspondência exata trabalhosa — a pesquisa difusa dobra a eficiência!

![x tldr --fz](/pt-pt/image/mod/tldr.1_2.en.webp)

::: tip Visão geral dos recursos interativos
O `x tldr --fz` tem vários recursos interativos práticos:
:::

::::ul
:::li **Troca de sistema**: pressiona `Ctrl-a` para alternar rapidamente entre mostrar todos os comandos do sistema ou apenas os comandos do teu sistema atual, atendendo às diferentes necessidades de consulta por plataforma.
:::
:::li **Troca de visualização**: com `<TAB>` ou `Ctrl-s`, tu alternas entre três modos de visualização — linha única compacta, informações principais e lista completa — para encontrar o estilo de navegação que melhor combina com ti.
:::
:::li **Personalização do layout**: `Ctrl-r` deixa-te alternar livremente o layout da janela de prévia (oculta/em baixo/à direita), enquanto `Ctrl-w` controla se o conteúdo da prévia quebra em linhas, criando uma experiência personalizada.
:::
:::li **Prévia em tempo real**: o painel à direita exibe o conteúdo tldr em tempo real do comando selecionado, permitindo pré-visualizar o uso sem sair da interface atual e depois pressionar Enter para ver os detalhes.
:::
::::

- **x tldr**

  Desde a v0.6.5, o `x tldr` integra os módulos do x-cmd e os documentos TLDR mantidos pela própria equipa, permitindo que os utilizadores obtenham conteúdo de várias fontes ao mesmo tempo por meio de palavras-chave.

- **Otimização para a região da China: dados do tldr alojados no Gitee**

  Como as fontes de dados do tldr ficam alojadas no GitHub, o acesso pode ser restringido na China. A equipa do x-cmd comprimiu e empacotou os dados por idioma usando xz e os hospedou no Gitee, melhorando muito a velocidade de download e a experiência dos utilizadores locais.


## Prática: domina facilmente os comandos do Git

Suponha que tu queiras aprender rapidamente os comandos do `git`, basta digitar:

```sh
x tldr git
```

![x tldr git](/pt-pt/image/mod/tldr.1_3.en.webp)

Simples, certo? Se tu precisares de exemplos mais específicos, como `git clone`, basta digitar:

```sh
x tldr git clone
```

![x tldr git clone](/pt-pt/image/mod/tldr.1_4.en.webp)

Vê na hora exemplos de uso de `git clone` concisos e claros para ajudar-te a começar rapidamente!

## Personaliza o teu idioma: fale chinês, mais conveniente!

O `x tldr` tem suporte a vários idiomas! Queres usar o chinês? Sem problema! Usa os códigos `zh` (chinês simplificado) ou `zh_TW` (chinês tradicional) para definir o teu idioma preferido:

```sh
x tldr --lang zh
```

::: tip
Queres saber quais idiomas são compatíveis? Basta digitar `x tldr --lang` para ver a lista completa!
:::

## Fique atualizado: domina sempre as dicas de comandos mais recentes

O mundo da linha de comandos evolui todos os dias, e o `x tldr` também é atualizado regularmente. Usa o comando `x tldr --update` para garantir que tu sempre tenhas os exemplos de comandos mais recentes, permanecendo na vanguarda da tecnologia!

```sh
x tldr --update
```
