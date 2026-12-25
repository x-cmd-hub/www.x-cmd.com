---
url: /pt-pt/mod/cve/data.md
---
# x cve data

Gerir a cache local de CVE; consultar a sua localização, estado e URL base

## Exemplos

Mostrar o local da cache, o mirror e a idade dos ficheiros por ano

```sh
x cve data status
```

Atualizar em paralelo o manifesto e todos os ficheiros por ano

```sh
x cve data update
```

Imprimir o diretório raiz da cache

```sh
x cve data root
```

Imprimir o URL base upstream com que o fetcher comunica

```sh
x cve data base
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Mostrar o diretório da cache, o mirror e a idade dos ficheiros por ano (subcomando predefinido) |
| [x cve data update](#x-cve-data-update) | Atualizar o manifesto e todos os ficheiros por ano (HTTP/2 em paralelo) |
| [x cve data root](#x-cve-data-root) | Imprimir o caminho raiz da cache em disco |
| [x cve data index](#x-cve-data-index) | Imprimir o caminho em disco do index.tsv |
| [x cve data year](#x-cve-data-year) | Imprimir o caminho em disco do cve-YYYY.tsv para o ano indicado |
| [x cve data base](#x-cve-data-base) | Imprimir o URL base upstream (depende de --tag / --ghproxy) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | Descarregar o index.tsv se estiver em falta ou desatualizado (TTL de 1 dia) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | Descarregar o cve-YYYY.tsv se estiver em falta ou desatualizado (1 dia para o ano atual, 30 dias para anos anteriores) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Descarregar vários anos em lote numa única chamada do curl (multiplexagem HTTP/2) |
| [x cve data fetch](#x-cve-data-fetch) | Descarregar um único URL para um ficheiro (interface avançada) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Descarregar vários URLs em paralelo (interface avançada) |


### x cve data status

Mostrar o diretório da cache, o mirror e a idade dos ficheiros por ano (subcomando predefinido)


- **Utilização**:

```sh
x cve data status
```

### x cve data update

Atualizar o manifesto e todos os ficheiros por ano (HTTP/2 em paralelo)


- **Utilização**:

```sh
x cve data update|refresh
```

### x cve data root

Imprimir o caminho raiz da cache em disco


- **Utilização**:

```sh
x cve data root
```

### x cve data index

Imprimir o caminho em disco do index.tsv


- **Utilização**:

```sh
x cve data index
```

### x cve data year

Imprimir o caminho em disco do cve-YYYY.tsv para o ano indicado


- **Utilização**:

```sh
x cve data year <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ano com 4 dígitos, por exemplo 2024 |


### x cve data base

Imprimir o URL base upstream (depende de --tag / --ghproxy)


- **Utilização**:

```sh
x cve data base
```

### x cve data ensure-index

Descarregar o index.tsv se estiver em falta ou desatualizado (TTL de 1 dia)


- **Utilização**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

Descarregar o cve-YYYY.tsv se estiver em falta ou desatualizado (1 dia para o ano atual, 30 dias para anos anteriores)


- **Utilização**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Descarregar vários anos em lote numa única chamada do curl (multiplexagem HTTP/2)


- **Utilização**:

```sh
x cve data ensure-years
```

### x cve data fetch

Descarregar um único URL para um ficheiro (interface avançada)


- **Utilização**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Descarregar vários URLs em paralelo (interface avançada)


- **Utilização**:

```sh
x cve data fetch-parallel
```