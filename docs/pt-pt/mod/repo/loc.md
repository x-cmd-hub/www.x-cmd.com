---
url: /pt-pt/mod/repo/loc.md
---
# x repo loc

Contar as linhas de código no clone local (tokei)


::: tip
Divisão de trabalho com `x repo card`: o placar funciona apenas pela API e nunca toca no disco; o loc é o único caminho que clona ou atualiza e lê uma árvore de trabalho. As respetivas estatísticas de linguagem também medem coisas diferentes — o `language:` do placar são **bytes** do GitHub linguist no branch predefinido, enquanto o loc conta **linhas físicas** da árvore local. O linguist ignora caminhos vendorizados ou gerados que o tokei conta, por isso é esperado que os dois divirjam.
:::

::: tip
`total.code` é o próprio Total do tokei e **não** equivale à soma das linhas por linguagem: o código embebido noutros ficheiros (blocos delimitados em Markdown, ...) conta para o Total, mas não para a respetiva linguagem hospedeira. O Total é a resposta honesta para «quantas linhas tem este repositório», por isso é apresentado tal como está em vez de ser substituído pela soma de aparência mais arrumada.
:::

::: tip
Uma árvore de trabalho suja faz a atualização falhar (o merge é bloqueado). Isso não é fatal: a árvore é contada tal como está no disco, o YAML ganha uma linha `stale: true` e o cabeçalho da tabela é anotado com `(not refreshed)`. A forma `<id>@<wtname>` nunca despoleta uma atualização — conta essa worktree tal como está.
:::


## Exemplos

Básico: o --auto predefinido apresenta uma tabela colorida em TTY e YAML em pipe/redirecionamento

```sh
x repo loc jqlang/jq
```

Extrai o total: code / comments / blanks / files via yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Conta uma worktree: @&lt;wtname&gt; aponta diretamente para essa árvore e dispensa a atualização

```sh
x repo loc x-bash/repo@feat~auth
```

## Utilização

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tty` | Forçar a saída em tabela colorida |
| `--yml` | Forçar a saída YAML bruta |
| `--auto` | Selecionar automaticamente o formato de saída (predefinição; TTY -&gt; --tty, pipe/redirecionamento -&gt; --yml) |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Id do repositório; resolvido como em qualquer outro subcomando do x repo — owner/repo, gh/owner/repo, uma consulta difusa com / inicial ou &lt;id&gt;@&lt;wtname&gt; para visar uma worktree |


### x repo loc id

Id do repositório; resolvido como em qualquer outro subcomando do x repo — owner/repo, gh/owner/repo, uma consulta difusa com / inicial ou &lt;id&gt;@&lt;wtname&gt; para visar uma worktree


- **Utilização**:

```sh
x repo loc id
```