---
url: /pt-pt/mod/ccal/ls.md
---
# x ccal ls

Listar os dados do calendário em vários formatos (vista de dia/semana/mês/ano).



Dados fornecidos:
- Vista de dia/mês: data, data lunar, jianchu (值星), dia da semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), feriado
- Resumo do mês: ano_mês, lista de jieqi, tiaoxiu_xiu (folga), tiaoxiu_gong (trabalho)
- Vista do ano: ano, xuanyuan, signo do zodíaco, meses intercalares, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY imprime tabela / Pipe imprime TSV
:::


## Utilização

```sh
x ccal ls [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Data (AAAA-MM-DD), mês (AAAA-MM) ou ano (AAAA). Por defeito, o mês atual. |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Saída em formato de lista YML. Cada item começa com '- ', formando uma lista YAML válida. |
| `--tsv` | Saída em formato TSV (valores separados por tabulações) |
| `--csv` | Saída em formato CSV (valores separados por vírgulas) |
| `--tty` | Forçar o modo TTY (saída em tabela) |
