---
url: /pt-pt/mod/find.md
---
# x find

100 % compatível com as expressões nativas do find; poda automaticamente diretórios de ruído para acelerar a pesquisa. Exclui por defeito diretórios ocultos, node_modules e __pycache__. Em $HOME, exclui automaticamente diretórios de plataforma para evitar diálogos de permissão.


::: tip
Atenção! Três dimensões de poda: (1) diretórios ocultos — a principal fonte de ruído; a regra geral para .* e --unhide isenta diretórios específicos; (2) ruído do projeto — por defeito apenas node_modules e __pycache__, --prune acrescenta mais; (3) HOME — os diretórios de plataforma são excluídos automaticamente (macOS: Applications, Library etc.) para evitar diálogos de permissão; ativo apenas quando a raiz da pesquisa é $HOME, desativado por --no-homeprune.
:::

::: tip
--prune e --unhide aceitam o separador : para vários valores: --prune vendor:venv equivale a --prune vendor --prune venv.
:::

::: tip
Em projetos git, prefere git ls-files e git grep para uma pesquisa indexada mais rápida. Para pesquisa em todo o sistema, usa mdfind (macOS) ou locate (Linux).
:::

::: tip
Usa x bfind para uma pesquisa BFS (em largura): partilha as mesmas regras de poda e os resultados são ordenados por profundidade (primeiro os superficiais). Profundidade predefinida 3, ajustável com -d.
:::

::: tip
Princípio: find ROOT ! \( [controlo de diretórios ocultos] -prune -o &lt;item1&gt; -prune -o &lt;item2&gt; -prune ... \) [expressão do utilizador]. As três dimensões são um modelo mental: --prune aceita qualquer nome de diretório, incluindo ocultos, e gera uma condição de poda separada. Se --unhide e --prune apontarem para o mesmo diretório oculto, este continuará a ser excluído.
:::


## Exemplos

Procurar ficheiros .ts (exclui automaticamente diretórios ocultos e ruído)

```sh
x find . -name "*.ts"
```

Manter .vscode e .claude, procurar ficheiros json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Adicionar build e release à lista de exclusões

```sh
x find --prune build:release -- . -name "*.go"
```

Procurar json em HOME, desativar a poda de HOME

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

## Utilização

```sh
x find
```