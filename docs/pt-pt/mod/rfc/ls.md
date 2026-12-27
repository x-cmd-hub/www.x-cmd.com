---
url: /pt-pt/mod/rfc/ls.md
---
# x rfc ls

Listar todos os documentos RFC


::: tip
Vai usar pipe com grep/awk/jq? A saída padrão é TSV
:::

::: tip
Importando para Excel/pandas para análise? Use --csv para obter CSV
:::

::: tip
Quer navegar interativamente no tty? Omita a flag — a TUI é o padrão no tty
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
| `--csv` | Gerar saída CSV (para planilha ou importação no pandas) |
| `--tsv` | Gerar saída TSV — padrão para uso em pipe, mantido explícito por clareza |
| `--app` | Abrir a TUI interativa (também o padrão no tty) |
