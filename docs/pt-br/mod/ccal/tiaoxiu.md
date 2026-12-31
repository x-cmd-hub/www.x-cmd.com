---
url: /pt-br/mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

Ver os próximos feriados, fins de semana e dias de trabalho compensado a partir de uma data inicial.



Campos de saída: data, dia da semana, xiuxi (假/工/休), motivo
- 假 = feriado (feriado oficial ou fim de semana adjacente a um feriado)
- 工 = dia de trabalho (trabalho compensado)
- 休 = dia de descanso (fim de semana normal)


::: tip
TTY imprime uma tabela colorida / Pipe imprime TSV
:::


## Exemplo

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

## Uso

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data de início (AAAA-MM-DD, por padrão hoje) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-n`, `--count` | Número de dias a consultar (padrão 50) |
| `--hide-plain-rest` | Excluir os fins de semana normais (休), mostrar apenas os feriados (假) e os dias de trabalho compensado (工) |
| `--yml` | Saída em formato de lista YML. |
| `--tsv` | Saída em formato TSV (valores separados por tabulação) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar modo TTY (saída em tabela) |
