---
url: /pt-pt/mod/stat/cookbook-1.md
---

# x stat - Visualizador melhorado de informações de ficheiros

O comando `x stat` é um melhoramento do comando `stat` padrão, oferecendo uma funcionalidade mais rica, com vários formatos de saída (JSON, CSV, TSV) e uma interface de utilizador interativa (TUI). Ele ajuda-te a ver as informações dos ficheiros de forma mais conveniente e rápida.

## Início rápido

### Ver todas as informações de ficheiros do diretório atual

Usa o comando `x stat` para ver as informações detalhadas de todos os ficheiros do diretório atual, exibidas por defeito em TUI (Text User Interface):

```bash
x stat
```

**demo**

### Ver as informações de um ficheiro específico

Para ver as informações de ficheiros específicos, basta passar o nome do ficheiro como argumento:

```bash
x stat testfile.txt
```

Isso exibe as informações detalhadas do ficheiro `testfile.txt`.

### Diferentes formatos de saída

O `x stat` tem suporte a vários formatos de saída, facilitando a importação dos dados em outras ferramentas ou programas:

::::ul
:::li Formato JSON
Usa a opção `-j` ou `--json` para a saída no formato JSON
```bash
x stat -j
```
:::

:::li Formato CSV
Usa a opção `-c` ou `--csv` para a saída no formato CSV
```bash
x stat -c
```
:::

:::li Formato TSV
Usa a opção `-t` ou `--tsv` para a saída no formato TSV
```bash
x stat -t
```
:::
::::

### Interface de utilizador interativa (TUI)

Por defeito, o `x stat` usa TUI para exibir as informações dos ficheiros, oferecendo uma experiência de visualização mais intuitiva. Tu podes usar as setas do teclado e a barra de espaço para navegar pelas informações dos ficheiros. Se quiseres forçar o TUI, usa a opção `--app`:

```bash
x stat --app
```

::: tip
O x stat tem suporte a vários formatos de saída para atender às necessidades de diferentes cenários
:::

## Mais informações

Visita nossa página inicial para mais informações: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
