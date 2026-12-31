---
url: /pt-br/mod/ccal/ls.md
---
# x ccal ls

Listar os dados do calendário em vários formatos (visão de dia/semana/mês/ano).



Dados fornecidos:
- Visão de dia/mês: data, data lunar, jianchu (值星), dia da semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), feriado
- Resumo do mês: ano_mês, lista de jieqi, tiaoxiu_xiu (folga), tiaoxiu_gong (trabalho)
- Visão do ano: ano, xuanyuan, signo do zodíaco, meses intercalares, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY imprime tabela / Pipe imprime TSV
:::


## Uso

```sh
x ccal ls [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data (AAAA-MM-DD), mês (AAAA-MM) ou ano (AAAA). Por padrão, o mês atual. |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato de lista YML. Cada item começa com '- ', formando uma lista YAML válida. |
| `--tsv` | Saída em formato TSV (valores separados por tabulação) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar modo TTY (saída em tabela) |
