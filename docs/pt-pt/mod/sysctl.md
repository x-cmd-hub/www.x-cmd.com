---
url: /pt-pt/mod/sysctl.md
---
# x sysctl

Um módulo aprimorado para sysctl, com o objetivo de oferecer uma maneira mais intuitiva de visualizar os parâmetros do kernel.

Ele oferece suporte ao modo interativo, a vários formatos de saída e a recursos de filtragem flexíveis, simplificando muito a visualização e a análise dos parâmetros do kernel.

## Exemplos

Exibe os parâmetros do kernel em um aplicativo TUI interativo se a saída for para um terminal; caso contrário, em formato TSV

```sh
x sysctl
```

Pesquisar e visualizar interativamente os parâmetros do kernel usando fzf

```sh
x sysctl fz
```

Listar os parâmetros do kernel em formato TSV (valores separados por tabulação)

```sh
x sysctl --tsv
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sysctl fz](/pt-pt/mod/sysctl/fz.md) | Pesquisar e visualizar interativamente os parâmetros do kernel usando fzf |
