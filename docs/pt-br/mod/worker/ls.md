---
url: /pt-br/mod/worker/ls.md
---
# x worker ls

Listar todos os workers


::: tip TSV por padrão. As colunas são: name (nome do worker), pid (ID do processo), fingerprint (impressão digital do processo), stime (época de início), state (ongoing / done).
Use --json ou --yml para saída estruturada.
:::


## Uso

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--tsv` | Saída em formato TSV |
| `--json` | Saída em formato JSON |
| `--yml` | Saída em formato YAML |
