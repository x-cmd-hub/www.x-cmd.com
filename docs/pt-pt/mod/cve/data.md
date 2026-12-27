---
url: /pt-pt/mod/cve/data.md
---
# x cve data

Gerenciar o cache local de CVE; consultar sua localização, status e URL base

## Exemplos

Mostrar o local do cache, o mirror e a idade dos arquivos por ano

```sh
x cve data status
```

Atualizar em paralelo o manifesto e todos os arquivos por ano

```sh
x cve data update
```

Imprimir o diretório raiz do cache

```sh
x cve data root
```

Imprimir a URL base upstream com que o fetcher se comunica

```sh
x cve data base
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Mostrar o diretório do cache, o mirror e a idade dos arquivos por ano (subcomando padrão) |
| [x cve data update](#x-cve-data-update) | Atualizar o manifesto e todos os arquivos por ano (HTTP/2 em paralelo) |
| [x cve data root](#x-cve-data-root) | Imprimir o caminho raiz do cache em disco |
| [x cve data index](#x-cve-data-index) | Imprimir o caminho em disco do index.tsv |
| [x cve data year](#x-cve-data-year) | Imprimir o caminho em disco do cve-YYYY.tsv para o ano informado |
| [x cve data base](#x-cve-data-base) | Imprimir a URL base upstream (depende de --tag / --ghproxy) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | Baixar o index.tsv se ausente ou desatualizado (TTL de 1 dia) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | Baixar o cve-YYYY.tsv se ausente ou desatualizado (1 dia para o ano atual, 30 dias para anos anteriores) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Baixar vários anos em lote em uma única chamada do curl (multiplexação HTTP/2) |
| [x cve data fetch](#x-cve-data-fetch) | Baixar uma única URL para um arquivo (interface avançada) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Baixar várias URLs em paralelo (interface avançada) |


### x cve data status

Mostrar o diretório do cache, o mirror e a idade dos arquivos por ano (subcomando padrão)


- **Utilização**:

```sh
x cve data status
```

### x cve data update

Atualizar o manifesto e todos os arquivos por ano (HTTP/2 em paralelo)


- **Utilização**:

```sh
x cve data update|refresh
```

### x cve data root

Imprimir o caminho raiz do cache em disco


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

Imprimir o caminho em disco do cve-YYYY.tsv para o ano informado


- **Utilização**:

```sh
x cve data year <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ano com 4 dígitos, por exemplo 2024 |


### x cve data base

Imprimir a URL base upstream (depende de --tag / --ghproxy)


- **Utilização**:

```sh
x cve data base
```

### x cve data ensure-index

Baixar o index.tsv se ausente ou desatualizado (TTL de 1 dia)


- **Utilização**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

Baixar o cve-YYYY.tsv se ausente ou desatualizado (1 dia para o ano atual, 30 dias para anos anteriores)


- **Utilização**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Baixar vários anos em lote em uma única chamada do curl (multiplexação HTTP/2)


- **Utilização**:

```sh
x cve data ensure-years
```

### x cve data fetch

Baixar uma única URL para um arquivo (interface avançada)


- **Utilização**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Baixar várias URLs em paralelo (interface avançada)


- **Utilização**:

```sh
x cve data fetch-parallel
```