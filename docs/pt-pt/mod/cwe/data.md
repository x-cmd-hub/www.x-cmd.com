---
url: /pt-pt/mod/cwe/data.md
---
# x cwe data

Gerenciar o cache local do CWE; consultar seu local, status e URL base

## Exemplos

Mostrar a localização da cache, o espelho e a idade do catálogo

```sh
x cwe data status
```

Voltar a transferir o catálogo do MITRE

```sh
x cwe data update
```

Imprimir o diretório raiz da cache

```sh
x cwe data root
```

Imprimir o URL base upstream com que o recuperador comunica

```sh
x cwe data base
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | Mostrar o diretório da cache, o espelho e a idade do catálogo (subcomando predefinido) |
| [x cwe data update](#x-cwe-data-update) | Atualizar o catálogo a partir do MITRE (força uma nova transferência) |
| [x cwe data root](#x-cwe-data-root) | Imprimir o caminho raiz da cache em disco |
| [x cwe data csv](#x-cwe-data-csv) | Imprimir o caminho em disco do 2000.csv guardado em cache |
| [x cwe data zip](#x-cwe-data-zip) | Imprimir o caminho em disco do 2000.csv.zip guardado em cache |
| [x cwe data base](#x-cwe-data-base) | Imprimir o URL base upstream (depende de --tag) |
| [x cwe data ensure](#x-cwe-data-ensure) | Transferir o catálogo se estiver em falta ou desatualizado (TTL de 30 dias) |
| [x cwe data fetch](#x-cwe-data-fetch) | Obter uma única URL para um ficheiro (saída de emergência) |


### x cwe data status

Mostrar o diretório da cache, o espelho e a idade do catálogo (subcomando predefinido)


- **Utilização**:

```sh
x cwe data status
```

### x cwe data update

Atualizar o catálogo a partir do MITRE (força uma nova transferência)


- **Utilização**:

```sh
x cwe data update|refresh
```

### x cwe data root

Imprimir o caminho raiz da cache em disco


- **Utilização**:

```sh
x cwe data root
```

### x cwe data csv

Imprimir o caminho em disco do 2000.csv guardado em cache


- **Utilização**:

```sh
x cwe data csv
```

### x cwe data zip

Imprimir o caminho em disco do 2000.csv.zip guardado em cache


- **Utilização**:

```sh
x cwe data zip
```

### x cwe data base

Imprimir o URL base upstream (depende de --tag)


- **Utilização**:

```sh
x cwe data base
```

### x cwe data ensure

Transferir o catálogo se estiver em falta ou desatualizado (TTL de 30 dias)


- **Utilização**:

```sh
x cwe data ensure
```

### x cwe data fetch

Obter uma única URL para um ficheiro (saída de emergência)


- **Utilização**:

```sh
x cwe data fetch
```