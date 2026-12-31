---
url: /pt-br/mod/find.md
---
# x find

100 % compatível com as expressões nativas do find; poda automaticamente diretórios de ruído para acelerar a busca. Exclui por padrão diretórios ocultos, node_modules e __pycache__. Em $HOME, exclui automaticamente diretórios de plataforma para evitar diálogos de permissão.


::: tip
Atenção! Três dimensões de poda: (1) diretórios ocultos — a principal fonte de ruído; a regra geral para .* e --unhide isenta diretórios específicos; (2) ruído do projeto — por padrão apenas node_modules e __pycache__, --prune acrescenta mais; (3) HOME — os diretórios de plataforma são excluídos automaticamente (macOS: Applications, Library etc.) para evitar diálogos de permissão; ativo apenas quando a raiz da busca é $HOME, desativado por --no-homeprune.
:::

::: tip
--prune e --unhide aceitam o separador : para vários valores: --prune vendor:venv equivale a --prune vendor --prune venv.
:::

::: tip
Em projetos git, prefira git ls-files e git grep por uma busca indexada mais rápida. Para busca em todo o sistema, use mdfind (macOS) ou locate (Linux).
:::

::: tip
Use x bfind para uma busca BFS (em largura): ele compartilha as mesmas regras de poda e os resultados são ordenados por profundidade (primeiro os rasos). Profundidade padrão 3, ajustável com -d.
:::

::: tip
Princípio: find ROOT ! \( [controle de diretórios ocultos] -prune -o &lt;item1&gt; -prune -o &lt;item2&gt; -prune ... \) [expressão do usuário]. As três dimensões são um modelo mental: --prune aceita qualquer nome de diretório, inclusive ocultos, e gera uma condição de poda separada. Se --unhide e --prune apontam para o mesmo diretório oculto, ele ainda será excluído.
:::


## Exemplo

Buscar arquivos .ts (exclui automaticamente diretórios ocultos e ruído)

```sh
x find . -name "*.ts"
```

Manter .vscode e .claude, buscar arquivos json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Adicionar build e release à lista de exclusões

```sh
x find --prune build:release -- . -name "*.go"
```

Buscar json em HOME, desativar a poda de HOME

```sh
x find --no-homeprune ~ -name "*.json"
```

Redefinir a lista de poda, excluir build e release

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

Todas as três dimensões desativadas, equivalente ao find puro

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Uso

```sh
x find
```