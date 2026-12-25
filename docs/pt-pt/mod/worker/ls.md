---
url: /pt-pt/mod/worker/ls.md
---
# x worker ls

Listar todos os workers


::: tip TSV por defeito. As colunas são: name (nome do worker), pid (ID do processo), fingerprint (impressão digital do processo), stime (época de início), state (ongoing / done).
Usa --json ou --yml para saída estruturada.
:::


## Utilização

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tsv` | Saída em formato TSV |
| `--json` | Saída em formato JSON |
| `--yml` | Saída em formato YAML |
