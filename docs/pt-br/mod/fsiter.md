---
url: /pt-br/mod/fsiter.md
---
# x fsiter

Itera e pesquisa arquivos/diretórios com opções de filtragem flexíveis.

Suporta travessia em profundidade, filtragem de arquivos/pastas e tratamento de arquivos ocultos.

Fornece listagem interativa e também funções de consulta amigáveis a scripts.



O comportamento padrão (sem subcomando) lista os itens não ocultos do diretório atual.


::: tip Opções de filtragem para --ls:
--file: Mostrar apenas arquivos

--folder: Mostrar apenas diretórios

--hidden: Incluir arquivos ocultos (começando com .)

--hidden-only: Mostrar apenas arquivos ocultos



Estas opções podem ser combinadas: --file --hidden mostra todos os arquivos, inclusive os ocultos.



Para scripts, use funções internas como --file_, --dir1_ etc.
:::


## Exemplo

Exemplo: Listar todos os itens não ocultos do diretório atual

```sh
x fsiter
```

Exemplo: Listar itens do diretório /tmp

```sh
x fsiter /tmp
```

Exemplo: Listar explicitamente o conteúdo do diretório

```sh
x fsiter --ls /home
```

Exemplo: Listar apenas arquivos (excluindo diretórios)

```sh
x fsiter --ls --file
```

Exemplo: Listar apenas diretórios

```sh
x fsiter --ls --folder
```

Exemplo: Listar todos os itens, incluindo os arquivos ocultos

```sh
x fsiter --ls --hidden
```

Exemplo: Listar apenas arquivos e diretórios ocultos

```sh
x fsiter --ls --hidden-only
```

Exemplo: Listar todos os arquivos, incluindo os ocultos

```sh
x fsiter --ls --file --hidden
```

Exemplo: Listar todos os diretórios em /var, incluindo os ocultos

```sh
x fsiter --ls --folder --hidden /var
```

Exemplo: Travessia DFS de /home/user, imprimir cada item (apenas filhos diretos)

```sh
x fsiter --dfs /home/user 0 0 echo
```

Exemplo: DFS com limite de profundidade (maxdepth=2, atual + 2 níveis)

```sh
x fsiter --dfs /home/user 0 2 echo
```

Exemplo: Contar o número de itens em /var/log

```sh
x fsiter --filecount /var/log
```

Exemplo: Verificar se o diretório está vazio

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

Exemplo: Verificar se existe no diretório atual um arquivo que corresponde ao padrão

```sh
x fsiter --exist .bashrc && echo "Found"
```

Exemplo: Contar todos os arquivos (inclusive os ocultos) em /etc

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

Exemplo: DFS com limite de profundidade 1, exibe o conteúdo dos arquivos (diretório atual + subdiretórios)

```sh
x fsiter --dfs . 0 1 cat
```

Exemplo: Listar arquivos de configuração ocultos com limite

```sh
x fsiter --ls --hidden ~/.config | head -20
```

Exemplo: Contar os executáveis em /usr/bin

```sh
x fsiter --filecount /usr/bin
```

Exemplo: Verificar e processar os arquivos que correspondem ao padrão

```sh
x fsiter --exist config && cat config*
```

Exemplo: Listar arquivos de log com detalhes

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

Exemplo: Calcular o MD5 de todos os arquivos de origem

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

Exemplo: Obter informações dos arquivos com limite de profundidade (maxdepth=2)

```sh
x fsiter --dfs /home 0 2 stat
```

Exemplo: Remover o diretório somente se estiver vazio

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

Exemplo: Contar os diretórios ocultos

```sh
x fsiter --ls --folder --hidden | wc -l
```

Exemplo: Salvar a contagem de arquivos em um arquivo

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

Exemplo: Listar todos os arquivos .sh no diretório atual

```sh
x fsiter --glob . "*.sh"
```

Exemplo: Listar todos os arquivos .conf em /etc

```sh
x fsiter --glob /etc "*.conf"
```

Exemplo: Listar todos os arquivos .c e .h

```sh
x fsiter --glob . "*.[ch]"
```

Exemplo: Listar itens que começam com test_ no diretório src

```sh
x fsiter --glob src "test_*"
```

Exemplo: Excluir todos os arquivos .log usando correspondência glob

```sh
x fsiter --glob . "*.log" | xargs rm
```

Exemplo: Listar o conteúdo de cron/default/ (a / final corresponde apenas a diretórios)

```sh
x fsiter --glob . "cron/default/"
```

Exemplo: Glob de vários níveis - encontrar crontab.tsv em qualquer subdiretório de job

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

Exemplo: Glob de vários níveis - encontrar crontab.tsv dois níveis abaixo em qualquer caminho

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fsiter --ls](/pt-br/mod/fsiter/--ls.md) | Listar o conteúdo do diretório com opções de filtragem (padrão se não houver subcomando) |
| [x fsiter --dfs](/pt-br/mod/fsiter/--dfs.md) | Travessia em profundidade da árvore de diretórios |
| [x fsiter --filecount](/pt-br/mod/fsiter/--filecount.md) | Contar o número de itens no diretório |
| [x fsiter --dirempty](/pt-br/mod/fsiter/--dirempty.md) | Verifica se o diretório está vazio (retorna 0 se vazio, 1 caso contrário) |
| [x fsiter --exist](/pt-br/mod/fsiter/--exist.md) | Verificar se existe no diretório atual um arquivo ou diretório que corresponda ao padrão |
| [x fsiter --count_](/pt-br/mod/fsiter/--count_.md) | Retornar a contagem de arquivos correspondentes pela variável x_ (procura *pattern* no diretório atual) |
| [x fsiter --glob](/pt-br/mod/fsiter/--glob.md) | Listar os itens que correspondem a um padrão glob no diretório especificado |
| [x fsiter --file_](/pt-br/mod/fsiter/--file_.md) | [Script] Obter todos os arquivos (separados por novas linhas, via x_) |
| [x fsiter --file1_](/pt-br/mod/fsiter/--file1_.md) | [Script] Obter apenas o primeiro arquivo (via x_) |
| [x fsiter --file01_](/pt-br/mod/fsiter/--file01_.md) | [Script] Obter o arquivo somente se existir exatamente um (via x_) |
| [x fsiter --dir_](/pt-br/mod/fsiter/--dir_.md) | [Script] Obter todos os diretórios (separados por novas linhas, via x_) |
| [x fsiter --dir1_](/pt-br/mod/fsiter/--dir1_.md) | [Script] Obter apenas o primeiro diretório (via x_) |
| [x fsiter --dir01_](/pt-br/mod/fsiter/--dir01_.md) | [Script] Obter o diretório somente se existir exatamente um (via x_) |
