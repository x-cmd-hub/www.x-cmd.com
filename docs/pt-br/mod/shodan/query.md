---
url: /pt-br/mod/shodan/query.md
---
# x shodan query

Pesquisa por consulta

## Exemplo

Listar as condições de consulta de pesquisa disponíveis

```sh
x shodan query ls
```

Listar as tags mais populares

```sh
x shodan query tag
```

Pesquisar consultas relacionadas a 80

```sh
x shodan query search 80
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | Listar as condições de consulta de pesquisa disponíveis |
| [x shodan query search](#x-shodan-query-search) | Pesquisar no diretório de consultas de pesquisa salvas |
| [x shodan query tag](#x-shodan-query-tag) | Listar as tags mais populares |


### x shodan query ls

Listar as condições de consulta de pesquisa disponíveis


- **Uso**:

```sh
x shodan query ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON brutos |
| `--csv` | emitir dados CSV brutos |
| `--app` | Exibir dados com interface de usuário interativa |


### x shodan query search

Pesquisar no diretório de consultas de pesquisa salvas


- **Uso**:

```sh
x shodan query search [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON brutos |
| `--csv` | emitir dados CSV brutos |
| `--app` | Exibir dados com interface de usuário interativa |


### x shodan query tag

Listar as tags mais populares


- **Uso**:

```sh
x shodan query tag [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | emitir dados JSON brutos |
| `--csv` | emitir dados CSV brutos |
| `--app` | Exibir dados com interface de usuário interativa |
