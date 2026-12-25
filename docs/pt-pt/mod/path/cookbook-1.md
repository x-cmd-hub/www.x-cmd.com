---
url: /pt-pt/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - Lidar com a variável PATH

## Visão interativa dos diretórios do PATH

Depois de executar o comando `x path`, o **x-cmd** oferece uma aplicação interativa onde o utilizador pode ver os diretórios introduzidos pelo PATH e informações mais detalhadas.

```sh
x path
```

![x path](/pt-pt/image/mod/path.1_1.webp)

Na aplicação interativa, a coluna da esquerda mostra os diretórios introduzidos pelo PATH e a coluna da direita mostra os ficheiros executáveis contidos nesses diretórios. A aplicação permite ver ainda mais informações dos ficheiros executáveis.

::: tip
Depois de selecionar uma opção e pressionar Enter, o x-cmd oferece um menu de operações do próximo passo, como trocar para o diretório selecionado, remover o diretório selecionado do PATH etc.
:::

## Usa o subcomando rm para remover diretórios do PATH

O `x path` afeta apenas a variável PATH do ambiente da sessão atual; não afeta a variável PATH do ambiente global.

Por exemplo, para remover o diretório `/opt/homebrew/bin` introduzido pela variável PATH no ambiente da sessão atual:

```sh
x path rm /opt/homebrew/bin
```

## Usa o subcomando uniq para remover diretórios duplicados do PATH

Quando existem vários diretórios idênticos no PATH, usar o comando `x path rm <dir>` remove todas as ocorrências desse diretório do PATH.

Se tu quiseres remover diretórios duplicados, executar o comando `x path uniq` faz a deduplicação rapidamente.

```sh
x path uniq
```

::: info
O x path uniq remove rapidamente diretórios duplicados do PATH, mantendo o PATH limpo
:::
