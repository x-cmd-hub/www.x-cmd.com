---
url: /pt-pt/mod/ddgo.md
---
# x ddgo

CLI do motor de pesquisa da Internet DuckDuckGo

## Exemplos

Exemplo: pesquisar informações sobre bash

```sh
x ddgo bash
```

Exemplo: obter os 10 melhores resultados de pesquisa do bash

```sh
x ddgo --top 10 bash
```

Exemplo: resultados de pesquisa do bash resumidos por IA

```sh
x ddgo --ai bash
```

Exemplo: pesquisar jq no x-cmd.com e gerar JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

Exemplo: obter 5 resultados do tutorial de python

```sh
x ddgo dump --top 5 python tutorial
```

Exemplo: ver os resultados da pesquisa numa interface interativa

```sh
x ddgo dump --app linux commands
```
## Introdução

O módulo ddgo é uma ferramenta de CLI para o mecanismo de pesquisa da internet DuckDuckGo

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ddgo dump](/pt-pt/mod/ddgo/dump.md) | Pesquisar e ver resultados |
| [x ddgo --ai](/pt-pt/mod/ddgo/--ai.md) | Usar IA para classificar as respostas mais relevantes e resumir o conteúdo correspondente |
| [x ddgo init](/pt-pt/mod/ddgo/init.md) | Inicializar a configuração do proxy no modo interativo |
| [x ddgo --cfg](/pt-pt/mod/ddgo/--cfg.md) | Gerir o proxy |
