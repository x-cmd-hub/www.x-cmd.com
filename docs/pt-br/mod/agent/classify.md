---
url: /pt-br/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Classifica o conteúdo em categorias predefinidas com um LLM (--category define as candidatas, o `-` posicional lê de stdin)


::: info classify usa um LLM para classificar o conteúdo em categorias predefinidas.
Defina as categorias candidatas com --category &lt;name&gt; &lt;description&gt; (repetível).

O conteúdo a classificar é passado como argumentos; um `-` inicial (ou `--pipe`, antes dos argumentos de conteúdo) lê de stdin/pipe,

e se argumentos também forem fornecidos, stdin é anexado como um bloco &lt;STDIN&gt;.

Sem conteúdo (e sem `-`), sai com um erro.

A saída tem duas seções: o nome da categoria na primeira linha, seguido de um motivo markdown de várias linhas.

Se nada corresponder, a categoria é UNKNOWN e o motivo lista as candidatas em ordem de probabilidade.
:::


## Exemplo

Exemplo: classificar comentários de usuários

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Exemplo: usar `-` para classificar conteúdo de um pipe

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Uso

```sh
x agent classify [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-`, `--pipe` | Lê conteúdo de stdin/pipe e o anexa como bloco &lt;STDIN&gt; após o conteúdo dos argumentos (deve estar antes dos argumentos de conteúdo) |
| `--category` | Define uma categoria candidata: --category &lt;name&gt; &lt;description&gt; (repetível) |
