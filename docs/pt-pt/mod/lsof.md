---
url: /pt-pt/mod/lsof.md
---
# x lsof

Um módulo aprimorado para o lsof, oferecendo uma experiência interativa mais intuitiva e uma saída de dados mais flexível.

Ele suporta a visualização de arquivos abertos em um aplicativo TUI, integra o fzf para busca interativa e permite exportar os resultados em formato TSV, CSV ou dados brutos para processamento posterior.

## Exemplos

Exibe os arquivos abertos em um aplicativo TUI interativo se a saída estiver sendo enviada a um terminal; caso contrário, em formato TSV

```sh
x lsof
```

Pesquise e visualize arquivos abertos interativamente usando o fzf

```sh
x lsof fz
```

Liste os arquivos abertos no formato TSV (valores separados por tabulação)

```sh
x lsof --tsv
```

Visualizar os arquivos abertos em um aplicativo TUI

```sh
x lsof --app
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x lsof fz](/pt-pt/mod/lsof/fz.md) | Pesquise e visualize arquivos abertos interativamente usando o fzf |
