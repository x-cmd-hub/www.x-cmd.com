---
url: /pt-pt/mod/sysctl.md
---
# x sysctl

Um módulo melhorado para sysctl, com o objetivo de oferecer uma forma mais intuitiva de ver os parâmetros do kernel.

Suporta o modo interativo, vários formatos de saída e funcionalidades de filtragem flexíveis, simplificando muito a visualização e a análise dos parâmetros do kernel.

## Exemplos

Apresenta os parâmetros do kernel numa aplicação TUI interativa se a saída for para um terminal; caso contrário, em formato TSV

```sh
x sysctl
```

Pesquisar e ver interativamente os parâmetros do kernel usando fzf

```sh
x sysctl fz
```

Listar os parâmetros do kernel em formato TSV (valores separados por tabulações)

```sh
x sysctl --tsv
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sysctl fz](/pt-pt/mod/sysctl/fz.md) | Pesquisar e ver interativamente os parâmetros do kernel usando fzf |
