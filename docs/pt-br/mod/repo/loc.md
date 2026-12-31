---
url: /pt-br/mod/repo/loc.md
---
# x repo loc

Contar as linhas de código no clone local (tokei)


::: tip
Divisão de trabalho com `x repo card`: o placar funciona apenas pela API e nunca toca o disco; o loc é o único caminho que clona ou atualiza e lê uma árvore de trabalho. Suas estatísticas de linguagem também medem coisas diferentes — o `language:` do placar são **bytes** do GitHub linguist no branch padrão, enquanto o loc conta **linhas físicas** da árvore local. O linguist ignora caminhos vendorizados ou gerados que o tokei conta, por isso é esperado que os dois divirjam.
:::

::: tip
`total.code` é o próprio Total do tokei e **não** equivale à soma das linhas por linguagem: código embutido em outros arquivos (blocos cercados em Markdown, ...) conta para o Total mas não para sua linguagem hospedeira. O Total é a resposta honesta para «quantas linhas tem este repositório», por isso é relatado como está em vez de ser substituído pela soma de aparência mais arrumada.
:::

::: tip
Uma árvore de trabalho suja faz a atualização falhar (o merge é bloqueado). Isso não é fatal: a árvore é contada como está em disco, o YAML ganha uma linha `stale: true` e o cabeçalho da tabela é anotado com `(not refreshed)`. A forma `<id>@<wtname>` nunca dispara uma atualização — ela conta aquele worktree como está.
:::


## Exemplo

Básico: o --auto padrão exibe uma tabela colorida em TTY e YAML em pipe/redirecionamento

```sh
x repo loc jqlang/jq
```

Extraia o total: code / comments / blanks / files via yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Conta um worktree: @&lt;wtname&gt; aponta direto para essa árvore e dispensa a atualização

```sh
x repo loc x-bash/repo@feat~auth
```

## Uso

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--tty` | Forçar saída em tabela colorida |
| `--yml` | Forçar saída YAML bruta |
| `--auto` | Selecionar automaticamente o formato de saída (padrão; TTY -&gt; --tty, pipe/redirecionamento -&gt; --yml) |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Id do repositório; resolvido como qualquer outro subcomando do x repo — owner/repo, gh/owner/repo, uma consulta difusa com / inicial ou &lt;id&gt;@&lt;wtname&gt; para mirar um worktree |


### x repo loc id

Id do repositório; resolvido como qualquer outro subcomando do x repo — owner/repo, gh/owner/repo, uma consulta difusa com / inicial ou &lt;id&gt;@&lt;wtname&gt; para mirar um worktree


- **Uso**:

```sh
x repo loc id
```