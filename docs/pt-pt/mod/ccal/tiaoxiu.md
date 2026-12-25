---
url: /pt-pt/mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

Ver os próximos feriados, fins de semana e dias de trabalho de compensação a partir de uma data inicial.



Campos de saída: data, dia da semana, xiuxi (假/工/休), motivo
- 假 = feriado (feriado oficial ou fim de semana adjacente a um feriado)
- 工 = dia de trabalho (trabalho de compensação)
- 休 = dia de descanso (fim de semana normal)


::: tip
TTY imprime uma tabela a cores / Pipe imprime TSV
:::


## Exemplos

Ver o calendário de folgas dos próximos 30 dias

```sh
x ccal tiaoxiu -n 30
```

Ver os feriados e fins de semana de todo o ano

```sh
x ccal tiaoxiu -n 365 2026-01
```

Mostrar apenas feriados e dias de trabalho, excluir o descanso normal de fim de semana

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Utilização

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data de início (AAAA-MM-DD, por defeito hoje) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-n`, `--count` | Número de dias a consultar (predefinição: 50) |
| `--hide-plain-rest` | Excluir os fins de semana normais (休), mostrar apenas os feriados (假) e os dias de trabalho de compensação (工) |
| `--yml` | Saída em formato de lista YML. |
| `--tsv` | Saída em formato TSV (valores separados por tabulações) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar o modo TTY (saída em tabela) |
