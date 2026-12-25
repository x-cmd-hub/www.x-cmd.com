---
url: /pt-pt/mod/rfc/ls.md
---
# x rfc ls

Listar todos os documentos RFC


::: tip
Vais usar um pipe com grep/awk/jq? A saída predefinida é TSV
:::

::: tip
A importar para Excel/pandas para análise? Usa --csv para obter CSV
:::

::: tip
Queres navegar interativamente no tty? Omite a flag — a TUI é a predefinição no tty
:::


## Exemplos

Gerar saída CSV para importação no Excel/pandas

```sh
x rfc ls --csv
```

Abrir uma TUI interativa para navegar no tty

```sh
x rfc ls --app
```

## Utilização

```sh
x rfc ls [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Gerar saída CSV (para folha de cálculo ou importação no pandas) |
| `--tsv` | Gerar saída TSV — predefinição para uso em pipe, mantida explícita por clareza |
| `--app` | Abrir a TUI interativa (também a predefinição no tty) |
