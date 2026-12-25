---
url: /pt-pt/mod/emoji/cookbook-1.md
---

# x emoji - o teu assistente de emojis na linha de comandos

Ainda sofre para digitar ou encontrar um emoji específico na linha de comandos? Ou quer saber a que categoria um emoji pertence? O comando `x emoji` é o teu parceiro de força! Ele não só permite navegar e procurar com facilidade uma enorme quantidade de emojis, como também usá-los convenientemente em scripts ou documentos, e ainda manter a tua biblioteca local de emojis sincronizada com os padrões do Unicode.

Vamos rapidamente colocar em prática as funções principais do `x emoji` com alguns exemplos simples e práticos!

::: tip Dica
O `x emoji` é uma ferramenta de linha de comandos poderosa que tem suporte a navegação interativa, filtragem precisa, exportação de dados e atualizações automáticas.
:::

## Exploração interativa: o teu dicionário de emojis portátil

Às vezes tu só queres ver quais emojis interessantes existem, ou encontrar um a partir de uma impressão geral. Nesse caso, o jeito mais simples e direto é abrir a aplicação interativa do `x emoji`.

É só digitar no terminal:

::::ul
::: li Executa `x emoji`

```sh
x emoji
```

:::
::::

![emoji.1_1](/pt-pt/image/mod/emoji.1_1.webp)

:::: ul
::: li **Navegação com as setas**
Percorre a lista com ↑/↓.
:::
::: li **Painel de detalhes**
Inspeciona o glifo, a descrição, o grupo e os metadados relacionados.
:::
::: li **Procura**
A maioria dos seletores associa `/` à pesquisa, para saltares direto para o que quer.
:::
::::

É como ter um dicionário de emojis sempre atualizado e à mão — bem intuitivo e prático.

## Pesquisa precisa: filtra por categoria e subcategoria

Se tu já tens um alvo mais específico para o emoji que quer, como saber que ele pertence à categoria "smileys" na subcategoria "face-smiling", o comando `x emoji ls` ajuda a localizá-lo com precisão.

Suponha que tu queiras encontrar todos os emojis da categoria "smileys" (Smileys & Emotion), subcategoria "face-smiling" (Smiling Faces); tu podes operar assim:

::::ul
::: li Listar por categoria e subcategoria

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/pt-pt/image/mod/emoji.1_2.webp)

Depois de executar, o terminal lista todos os emojis que atendem a essas duas condições. Isso é muito útil para encontrar rápido uma série de emojis relacionados, por exemplo, quando tu queres usar um conjunto de emojis de um tema específico num artigo ou em comentários de script.

::: tip Dica
Tu vês todas as opções de categoria e subcategoria disponíveis pelo `x emoji ls --help`.
:::

## Exportação de dados: formato CSV para processamento posterior

O `x emoji` não só permite ver emojis, como também exportar os resultados em diferentes formatos para o processamento posterior. O CSV (Comma-Separated Values) é um formato de dados tabulares comum, facilmente interpretado por diversos software de folha de cálculo ou linguagens de script.

Se quisermos exportar em CSV o resultado do comando anterior (procurar os emojis da categoria `smileys`, subcategoria `face-smiling`), basta acrescentar o parâmetro `--csv`:

::::ul
::: li Exportar como CSV

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/pt-pt/image/mod/emoji.1_3.webp)

Cada linha representa um emoji e contém a descrição, o próprio caractere do emoji, o subgrupo, o grupo principal, o code point Unicode, o status e a informação da versão do Unicode. Tu podes importar esses dados facilmente para folhas de cálculo ou analisá-los e usá-los com scripts.

## Fique em dia: atualiza a tua biblioteca de emojis

O mundo dos emojis também evolui o tempo todo. Os padrões Unicode lançam novos emojis regularmente. Para garantir que o comando `x emoji` usa a lista de emojis mais recente, tu precisas atualizar regularmente o pacote local de recursos de emoji.

A operação de atualização é bem simples:

::::ul
::: li Atualizar os dados locais de emoji

```sh
x emoji update
```

:::
::::

Depois de executar este comando, o `x emoji` descarrega o ficheiro de dados de emojis mais recente a partir das fontes oficiais ou de mirror (como o `unicode.org` ou os teus espelhos). É recomendável executar esse comando com regularidade para garantir o acesso a todos os emojis mais novos e mais legais!

::: warning Observação
Atualizar a biblioteca de emojis com regularidade garante que tu uses os emojis mais recentes, mas o primeiro download pode demorar um pouco, dependendo da velocidade da rede.
:::

---

Com esses exemplos do `tldr`, dominamos o uso principal do comando `x emoji`. Seja para navegar rápido, encontrar com precisão, exportar dados ou se manter atualizado, o `x emoji` oferece aos utilizadores de CLI uma solução de emojis poderosa e prática. Agora, vai experimentar esses comandos no teu terminal e deixa a tua experiência na linha de comandos mais divertida e colorida!
