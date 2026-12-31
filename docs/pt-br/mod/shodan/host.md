---
url: /pt-br/mod/shodan/host.md
---
# x shodan host

Ver e pesquisar informações de domínio

## Exemplo

Usar o Shodan para baixar alguns dados relacionados à Apple. (O padrão é o arquivo x_shodan_data.json.)

```sh
x shodan download --limit 10 apple
```

Extrair informações de porta dos dados baixados e exibir os resultados em formato CSV.

```sh
x shodan host csv -f x_shodan_data.json port
```

Listar as informações do host informado (8.8.8.8) usando a ferramenta Shodan

```sh
x shodan host ls 8.8.8.8
```

Usar o Shodan para pesquisar baidu.com e filtrar os resultados pela faceta (dimensão) "80"

```sh
x shodan search --facet 80 baidu.com
```

retorna o número total de resultados

```sh
x shodan host count google.com
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | IU interativa para visualizar informações |
| [x shodan host ll](#x-shodan-host-ll) | Tabela de terminal para visualizar informações |
| [x shodan host csv](#x-shodan-host-csv) | Converter dados JSON para o formato CSV e extrair as informações relevantes |
| [x shodan host count](#x-shodan-host-count) | retorna o número total de resultados |
| [x shodan host search](#x-shodan-host-search) | Pesquisar host no Shodan |
| [x shodan host download](#x-shodan-host-download) | Baixar os resultados da pesquisa e salvá-los em um arquivo JSON |


### x shodan host ls

IU interativa para visualizar informações


- **Uso**:

```sh
x shodan host ls
```

### x shodan host ll

Tabela de terminal para visualizar informações


- **Uso**:

```sh
x shodan host ll
```

### x shodan host csv

Converter dados JSON para o formato CSV e extrair as informações relevantes


- **Uso**:

```sh
x shodan host csv [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | caminho do arquivo JSON ou do arquivo compactado |


### x shodan host count

retorna o número total de resultados


- **Uso**:

```sh
x shodan host count
```

### x shodan host search

Pesquisar host no Shodan


- **Uso**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | consulta de pesquisa no Shodan |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--facet` | Uma lista de propriedades separadas por vírgulas sobre as quais obter informações resumidas |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | Listar todas as facetas de pesquisa |
| [x shodan host search filter](#x-shodan-host-search-filter) | Listar todas as opções de filtragem disponíveis durante a pesquisa |


### x shodan host search facet

Listar todas as facetas de pesquisa


- **Uso**:

```sh
x shodan host search facet
```

### x shodan host search filter

Listar todas as opções de filtragem disponíveis durante a pesquisa


- **Uso**:

```sh
x shodan host search filter
```

### x shodan host download

Baixar os resultados da pesquisa e salvá-los em um arquivo JSON


- **Uso**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | consulta de pesquisa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit` | Número máximo de itens para baixar. |
| `--all` | Baixar tudo |
| `--file` | Nome do arquivo |
