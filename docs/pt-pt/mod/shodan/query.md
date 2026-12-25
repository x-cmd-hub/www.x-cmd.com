---
url: /pt-pt/mod/shodan/query.md
---
# x shodan query

Pesquisa por consulta

## Exemplos

Listar as condições de consulta de pesquisa disponíveis

```sh
x shodan query ls
```

Listar as tags mais populares

```sh
x shodan query tag
```

Pesquisar consultas relacionadas com 80

```sh
x shodan query search 80
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | Listar as condições de consulta de pesquisa disponíveis |
| [x shodan query search](#x-shodan-query-search) | Pesquisar no diretório de consultas de pesquisa guardadas |
| [x shodan query tag](#x-shodan-query-tag) | Listar as tags mais populares |


### x shodan query ls

Listar as condições de consulta de pesquisa disponíveis


- **Utilização**:

```sh
x shodan query ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON em bruto |
| `--csv` | emitir dados CSV brutos |
| `--app` | Apresentar dados com interface de utilizador interativa |


### x shodan query search

Pesquisar no diretório de consultas de pesquisa guardadas


- **Utilização**:

```sh
x shodan query search [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON em bruto |
| `--csv` | emitir dados CSV brutos |
| `--app` | Apresentar dados com interface de utilizador interativa |


### x shodan query tag

Listar as tags mais populares


- **Utilização**:

```sh
x shodan query tag [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON em bruto |
| `--csv` | emitir dados CSV brutos |
| `--app` | Apresentar dados com interface de utilizador interativa |
