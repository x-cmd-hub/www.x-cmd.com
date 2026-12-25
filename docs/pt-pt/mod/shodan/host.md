---
url: /pt-pt/mod/shodan/host.md
---
# x shodan host

Ver e pesquisar informações de domínio

## Exemplos

Usar o Shodan para descarregar alguns dados relacionados com a Apple. (A predefinição é o ficheiro x_shodan_data.json.)

```sh
x shodan download --limit 10 apple
```

Extrair informações de porta dos dados descarregados e apresentar os resultados em formato CSV.

```sh
x shodan host csv -f x_shodan_data.json port
```

Listar as informações do host indicado (8.8.8.8) usando a ferramenta Shodan

```sh
x shodan host ls 8.8.8.8
```

Usar o Shodan para pesquisar baidu.com e filtrar os resultados pela faceta (dimensão) "80"

```sh
x shodan search --facet 80 baidu.com
```

devolve o número total de resultados

```sh
x shodan host count google.com
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | IU interativa para ver informações |
| [x shodan host ll](#x-shodan-host-ll) | Tabela de terminal para ver informações |
| [x shodan host csv](#x-shodan-host-csv) | Converter dados JSON para o formato CSV e extrair as informações relevantes |
| [x shodan host count](#x-shodan-host-count) | devolve o número total de resultados |
| [x shodan host search](#x-shodan-host-search) | Pesquisar host no Shodan |
| [x shodan host download](#x-shodan-host-download) | Descarregar os resultados da pesquisa e guardá-los num ficheiro JSON |


### x shodan host ls

IU interativa para ver informações


- **Utilização**:

```sh
x shodan host ls
```

### x shodan host ll

Tabela de terminal para ver informações


- **Utilização**:

```sh
x shodan host ll
```

### x shodan host csv

Converter dados JSON para o formato CSV e extrair as informações relevantes


- **Utilização**:

```sh
x shodan host csv [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | caminho do ficheiro JSON ou do ficheiro comprimido |


### x shodan host count

devolve o número total de resultados


- **Utilização**:

```sh
x shodan host count
```

### x shodan host search

Pesquisar host no Shodan


- **Utilização**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | consulta de pesquisa no Shodan |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--facet` | Uma lista de propriedades separadas por vírgulas sobre as quais obter informações resumidas |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | Listar todas as facetas de pesquisa |
| [x shodan host search filter](#x-shodan-host-search-filter) | Listar todas as opções de filtragem disponíveis durante a pesquisa |


### x shodan host search facet

Listar todas as facetas de pesquisa


- **Utilização**:

```sh
x shodan host search facet
```

### x shodan host search filter

Listar todas as opções de filtragem disponíveis durante a pesquisa


- **Utilização**:

```sh
x shodan host search filter
```

### x shodan host download

Descarregar os resultados da pesquisa e guardá-los num ficheiro JSON


- **Utilização**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | consulta de pesquisa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--limit` | Número máximo de itens a descarregar. |
| `--all` | Descarregar tudo |
| `--file` | Nome do ficheiro |
