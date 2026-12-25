---
url: /pt-pt/mod/lsof.md
---
# x lsof

Um módulo aprimorado para o lsof, que oferece uma experiência interativa mais intuitiva e uma saída de dados mais flexível.

Permite visualizar ficheiros abertos numa aplicação TUI, integra o fzf para pesquisa interativa e permite exportar os resultados em formato TSV, CSV ou dados em bruto para processamento posterior.

## Exemplos

Apresenta os ficheiros abertos numa aplicação TUI interativa se a saída estiver a ser enviada para um terminal; caso contrário, em formato TSV

```sh
x lsof
```

Pesquisa e visualiza ficheiros abertos interativamente usando o fzf

```sh
x lsof fz
```

Lista os ficheiros abertos no formato TSV (valores separados por tabulação)

```sh
x lsof --tsv
```

Visualizar os ficheiros abertos numa aplicação TUI

```sh
x lsof --app
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x lsof fz](/pt-pt/mod/lsof/fz.md) | Pesquisa e visualiza ficheiros abertos interativamente usando o fzf |
