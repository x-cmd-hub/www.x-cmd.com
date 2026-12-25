---
url: /pt-pt/mod/install/cookbook-1.md
---

# x install - O canivete suíço para instalar software em qualquer plataforma

No mundo da linha de comandos, instalar software é tarefa comum. Mas tu já se frustraste ao procurar e executar os comandos de instalação certos em sistemas operativos diferentes (distribuições Linux, macOS, Windows/WSL)? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Gestores de pacotes diferentes, formatos de comando diferentes, às vezes exigindo PPAs ou configuração de código-fonte — tudo isso consegue atrapalhar o teu fluxo de trabalho.

Agora, com o `x install`, tu podes dizer adeus a esses transtos! Como um canivete suíço, ele quer ser o teu ponto de entrada único para instalar software, ajudando-te a encontrar rápido e executar os comandos de instalação adequados ao teu sistema atual.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Exploração interativa: o teu mercado de software pessoal

Quando tu só tens uma ideia vaga do software que queres instalar, ou queres ver que tesouros o `x install` guarda na tua coleção, executar o comando `x install` direto abre uma interface interativa poderosa (normalmente baseada no `fzf` ou em ferramentas semelhantes).

```sh
x install
```

![x install](/pt-pt/image/mod/install.1_1.en.webp)

Nessa interface, tu podes:

::::ol
:::li Pesquisa difusa
Digita palavras-chave e a lista vai filtrando em tempo real, encontrando rapidinho o software que tu precisas
:::

:::li Prévia em tempo real
Seleciona um software e a janela de prévia à direita mostra na hora os detalhes dele, entre eles:
- Nome do software
- Site oficial
- Descrição
- Linguagem principal
- **Comando de instalação principal (cmd)**: o `x install` mostra de forma inteligente o método de instalação mais adequado e a sua origem, com base no teu sistema operativo e ambiente atual
:::

:::li Selecionar e executar
Depois de achar o software que tu queres, prime Enter e o `x install` te guia para confirmar e executar o comando de instalação escolhido
:::
::::

Essa experiência interativa é como ter um mercado de software portátil e sempre à mão!

## Golpe certeiro: obtém as instruções de instalação direto

Se tu já sabes exatamente qual software quer instalar, como `docker` ou `dust`, pode passar o nome do software direto como argumento para o `x install`.

```sh
x install docker
x install dust
```

O `x install` consulta rapidinho as informações do `docker`, analisa o ambiente do teu sistema atual (se é Ubuntu ou macOS, por exemplo) e lista de forma clara os comandos de instalação recomendados. Se existirem vários métodos de instalação (gestores de pacotes do sistema, scripts oficiais, Snap etc.), ele pode oferecer opções para escolheres. Depois da confirmação, a instalação começa.

Seja ferramenta de desenvolvimento comum ou utilitário de nicho, desde que esteja na base de dados do `x install`, tu pegas as instruções de instalação rápido e executas a instalação por esse caminho.

## Fique em dia: atualiza a base de dados de instalações

O mundo do software muda rápido, e novas versões e métodos de instalação aparecem o tempo todo. Para que as informações do `x install` continuem precisas e úteis, é preciso atualizar os metadados de vez em quando.

```sh
x install --update
```

::: tip
Com esse comando, o x-cmd procura a base de dados de instalações mais recente na fonte configurada, garantindo que tu encontres os métodos de instalação mais atuais e melhores
:::

---

O `x install` simplifica muito a complexidade de instalar software em várias plataformas, com uma interação enxuta e uma lógica de backend inteligente. Sejas tu iniciante na linha de comandos ou um veterano, ele economiza muito tempo procurando documentação e comandos, para possas focar no que importa. Experimenta o `x install` agora e sinta um fluxo de trabalho mais suave na linha de comandos!
