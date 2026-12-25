---
url: /pt-pt/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Classifica o conteúdo em categorias predefinidas com um LLM (--category define as candidatas, o `-` posicional lê do stdin)


::: info classify usa um LLM para classificar o conteúdo em categorias predefinidas.
Define as categorias candidatas com --category &lt;name&gt; &lt;description&gt; (repetível).

O conteúdo a classificar é passado como argumentos; um `-` inicial (ou `--pipe`, antes dos argumentos de conteúdo) lê do stdin/pipe,

e se também forem fornecidos argumentos, o stdin é anexado como um bloco &lt;STDIN&gt;.

Sem conteúdo (e sem `-`), sai com um erro.

A saída tem duas secções: o nome da categoria na primeira linha, seguido de uma justificação markdown de várias linhas.

Se nada corresponder, a categoria é UNKNOWN e a justificação lista as candidatas por ordem de probabilidade.
:::


## Exemplos

Exemplo: classificar comentários de utilizadores

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Exemplo: usar `-` para classificar conteúdo de um pipe

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Utilização

```sh
x agent classify [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-`, `--pipe` | Lê conteúdo do stdin/pipe e anexa-o como bloco &lt;STDIN&gt; após o conteúdo dos argumentos (tem de estar antes dos argumentos de conteúdo) |
| `--category` | Define uma categoria candidata: --category &lt;name&gt; &lt;description&gt; (repetível) |
