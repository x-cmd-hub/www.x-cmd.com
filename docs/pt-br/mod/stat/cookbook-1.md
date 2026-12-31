---
url: /pt-br/mod/stat/cookbook-1.md
---

# x stat - Visualizador aprimorado de informações de arquivos

O comando `x stat` é um aprimoramento do comando `stat` padrão, oferecendo uma funcionalidade mais rica, com vários formatos de saída (JSON, CSV, TSV) e uma interface de usuário interativa (TUI). Ele ajuda você a ver as informações dos arquivos de forma mais conveniente e rápida.

## Início rápido

### Ver todas as informações de arquivos do diretório atual

Use o comando `x stat` para ver as informações detalhadas de todos os arquivos do diretório atual, exibidas por padrão em TUI (Text User Interface):

```bash
x stat
```

**demo**

### Ver as informações de um arquivo específico

Para ver as informações de arquivos específicos, basta passar o nome do arquivo como argumento:

```bash
x stat testfile.txt
```

Isso exibe as informações detalhadas do arquivo `testfile.txt`.

### Diferentes formatos de saída

O `x stat` suporta vários formatos de saída, facilitando a importação dos dados em outras ferramentas ou programas:

::::ul
:::li Formato JSON
Use a opção `-j` ou `--json` para a saída no formato JSON
```bash
x stat -j
```
:::

:::li Formato CSV
Use a opção `-c` ou `--csv` para a saída no formato CSV
```bash
x stat -c
```
:::

:::li Formato TSV
Use a opção `-t` ou `--tsv` para a saída no formato TSV
```bash
x stat -t
```
:::
::::

### Interface de usuário interativa (TUI)

Por padrão, o `x stat` usa TUI para exibir as informações dos arquivos, oferecendo uma experiência de visualização mais intuitiva. Você pode usar as setas do teclado e a barra de espaço para navegar pelas informações dos arquivos. Se quiser forçar o TUI, use a opção `--app`:

```bash
x stat --app
```

::: tip
O x stat suporta vários formatos de saída para atender às necessidades de diferentes cenários
:::

## Mais informações

Visite nossa página inicial para mais informações: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
