---
url: /pt-pt/mod/ccal/info.md
---
# x ccal info

Ver informações detalhadas do calendário para uma data indicada, por defeito o dia atual.



Campos fornecidos: data, data lunar, dias do mês lunar, jianchu (值星), dia da semana,

bazi (干支), jieqi (节气), jieqi_next, feriado, xiuxi (休/工), yi (宜), ji (忌)


::: tip
TTY imprime um calendário a cores / Pipe imprime YML
:::


## Utilização

```sh
x ccal info [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data (AAAA-MM-DD, por defeito hoje) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato YML (chave: valor). Ideal para análise por IA a partir do pipe. |
| `--tsv` | Saída em formato TSV (valores separados por tabulações) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar o modo TTY (saída de calendário a cores) |
