---
url: /pt-br/mod/emoji/cookbook-1.md
---

# x emoji - seu assistente de emojis na linha de comando

Ainda sofre para digitar ou encontrar um emoji específico na linha de comando? Ou quer saber a que categoria um emoji pertence? O comando `x emoji` é o seu parceiro de força! Ele não só permite navegar e buscar com facilidade uma enorme quantidade de emojis, como também usá-los convenientemente em scripts ou documentos, e ainda manter a sua biblioteca local de emojis sincronizada com os padrões do Unicode.

Vamos rapidamente colocar em prática as funções principais do `x emoji` com alguns exemplos simples e práticos!

::: tip Dica
O `x emoji` é uma ferramenta de linha de comando poderosa que suporta navegação interativa, filtragem precisa, exportação de dados e atualizações automáticas.
:::

## Exploração interativa: seu dicionário de emojis portátil

Às vezes você só quer ver quais emojis interessantes existem, ou encontrar um a partir de uma impressão geral. Nesse caso, o jeito mais simples e direto é abrir o aplicativo interativo do `x emoji`.

É só digitar no terminal:

::::ul
::: li Rode `x emoji`

```sh
x emoji
```

:::
::::

![emoji.1_1](/pt-br/image/mod/emoji.1_1.webp)

:::: ul
::: li **Navegação com as setas**
Percorra a lista com ↑/↓.
:::
::: li **Painel de detalhes**
Inspecione o glifo, a descrição, o grupo e os metadados relacionados.
:::
::: li **Busca**
A maioria dos seletores associa `/` à busca, para você pular direto para o que quer.
:::
::::

É como ter um dicionário de emojis sempre atualizado e à mão — bem intuitivo e prático.

## Busca precisa: filtre por categoria e subcategoria

Se você já tem um alvo mais específico para o emoji que quer, como saber que ele pertence à categoria "smileys" na subcategoria "face-smiling", o comando `x emoji ls` ajuda a localizá-lo com precisão.

Suponha que você queira encontrar todos os emojis da categoria "smileys" (Smileys & Emotion), subcategoria "face-smiling" (Smiling Faces); você pode operar assim:

::::ul
::: li Listar por categoria e subcategoria

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/pt-br/image/mod/emoji.1_2.webp)

Depois de executar, o terminal lista todos os emojis que atendem a essas duas condições. Isso é muito útil para encontrar rápido uma série de emojis relacionados, por exemplo, quando você quer usar um conjunto de emojis de um tema específico em um artigo ou em comentários de script.

::: tip Dica
Você vê todas as opções de categoria e subcategoria disponíveis pelo `x emoji ls --help`.
:::

## Exportação de dados: formato CSV para processamento posterior

O `x emoji` não só permite ver emojis, como também exportar os resultados em diferentes formatos para o processamento posterior. O CSV (Comma-Separated Values) é um formato de dados tabulares comum, facilmente interpretado por diversos softwares de planilha ou linguagens de script.

Se quisermos exportar em CSV o resultado do comando anterior (buscar os emojis da categoria `smileys`, subcategoria `face-smiling`), basta acrescentar o parâmetro `--csv`:

::::ul
::: li Exportar como CSV

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/pt-br/image/mod/emoji.1_3.webp)

Cada linha representa um emoji e contém a descrição, o próprio caractere do emoji, o subgrupo, o grupo principal, o code point Unicode, o status e a informação da versão do Unicode. Você pode importar esses dados facilmente para planilhas ou analisá-los e usá-los com scripts.

## Fique em dia: atualize a sua biblioteca de emojis

O mundo dos emojis também evolui o tempo todo. Os padrões Unicode lançam novos emojis regularmente. Para garantir que o comando `x emoji` use a lista de emojis mais recente, você precisa atualizar regularmente o pacote local de recursos de emoji.

A operação de atualização é bem simples:

::::ul
::: li Atualizar os dados locais de emoji

```sh
x emoji update
```

:::
::::

Depois de executar este comando, o `x emoji` baixa o arquivo de dados de emojis mais recente a partir das fontes oficiais ou de mirror (como o `unicode.org` ou seus espelhos). É recomendável rodar esse comando com regularidade para garantir o acesso a todos os emojis mais novos e mais legais!

::: warning Observação
Atualizar a biblioteca de emojis com regularidade garante que você use os emojis mais recentes, mas o primeiro download pode demorar um pouco, dependendo da velocidade da rede.
:::

---

Com esses exemplos do `tldr`, dominamos o uso principal do comando `x emoji`. Seja para navegar rápido, encontrar com precisão, exportar dados ou se manter atualizado, o `x emoji` oferece aos usuários de CLI uma solução de emojis poderosa e prática. Agora, vá experimentar esses comandos no seu terminal e deixe a sua experiência na linha de comando mais divertida e colorida!
