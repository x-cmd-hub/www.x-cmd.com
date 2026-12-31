---
url: /pt-br/mod/install/cookbook-1.md
---

# x install - O canivete suíço para instalar software em qualquer plataforma

No mundo da linha de comando, instalar software é tarefa comum. Mas você já se frustrou ao procurar e executar os comandos de instalação certos em sistemas operacionais diferentes (distribuições Linux, macOS, Windows/WSL)? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Gerenciadores de pacotes diferentes, formatos de comando diferentes, às vezes exigindo PPAs ou configuração de código-fonte — tudo isso consegue atrapalhar o seu fluxo de trabalho.

Agora, com o `x install`, você pode dizer adeus a esses transtos! Como um canivete suíço, ele quer ser o seu ponto de entrada único para instalar software, ajudando você a encontrar rápido e executar os comandos de instalação adequados ao seu sistema atual.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Exploração interativa: seu mercado de software pessoal

Quando você só tem uma ideia vaga do software que quer instalar, ou quer ver que tesouros o `x install` guarda na sua coleção, rodar o comando `x install` direto abre uma interface interativa poderosa (normalmente baseada no `fzf` ou em ferramentas semelhantes).

```sh
x install
```

![x install](/pt-br/image/mod/install.1_1.en.webp)

Nessa interface, você pode:

::::ol
:::li Busca difusa
Digite palavras-chave e a lista vai filtrando em tempo real, encontrando rapidinho o software que você precisa
:::

:::li Prévia em tempo real
Selecione um software e a janela de prévia à direita mostra na hora os detalhes dele, entre eles:
- Nome do software
- Site oficial
- Descrição
- Linguagem principal
- **Comando de instalação principal (cmd)**: o `x install` mostra de forma inteligente o método de instalação mais adequado e a sua origem, com base no seu sistema operacional e ambiente atual
:::

:::li Selecionar e executar
Depois de achar o software que você quer, aperte Enter e o `x install` te guia para confirmar e executar o comando de instalação escolhido
:::
::::

Essa experiência interativa é como ter um mercado de software portátil e sempre à mão!

## Golpe certeiro: pegue as instruções de instalação direto

Se você já sabe exatamente qual software quer instalar, como `docker` ou `dust`, pode passar o nome do software direto como argumento para o `x install`.

```sh
x install docker
x install dust
```

O `x install` consulta rapidinho as informações do `docker`, analisa o ambiente do seu sistema atual (se é Ubuntu ou macOS, por exemplo) e lista de forma clara os comandos de instalação recomendados. Se existirem vários métodos de instalação (gerenciadores de pacotes do sistema, scripts oficiais, Snap etc.), ele pode oferecer opções para você escolher. Depois da confirmação, a instalação começa.

Seja ferramenta de desenvolvimento comum ou utilitário de nicho, desde que esteja no banco de dados do `x install`, você pega as instruções de instalação rápido e executa a instalação por esse caminho.

## Fique em dia: atualize o banco de dados de instalações

O mundo do software muda rápido, e novas versões e métodos de instalação aparecem o tempo todo. Para que as informações do `x install` continuem precisas e úteis, é preciso atualizar os metadados de vez em quando.

```sh
x install --update
```

::: tip
Com esse comando, o x-cmd busca o banco de dados de instalações mais recente na fonte configurada, garantindo que você encontre os métodos de instalação mais atuais e melhores
:::

---

O `x install` simplifica muito a complexidade de instalar software em várias plataformas, com uma interação enxuta e uma lógica de backend inteligente. Seja você iniciante na linha de comando ou um veterano, ele economiza muito tempo procurando documentação e comandos, para você poder focar no que importa. Experimente o `x install` agora e sinta um fluxo de trabalho mais suave na linha de comando!
