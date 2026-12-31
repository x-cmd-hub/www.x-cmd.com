---
url: /pt-br/mod/ccal/around.md
---
# x ccal around

Ver os ±7 dias ao redor de uma data indicada (15 dias no total), com dados do calendário ao nível do dia.



Dados fornecidos: data, data lunar, jianchu (值星), dia da semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), feriado


::: tip
TTY imprime tabela / Pipe imprime TSV
:::


## Uso

```sh
x ccal around [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data (AAAA-MM-DD, por padrão hoje) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato de lista YML. Cada item começa com '- ', formando uma lista YAML válida. |
| `--tsv` | Saída em formato TSV (valores separados por tabulação) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar modo TTY (saída em tabela) |
