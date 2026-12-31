---
url: /pt-br/mod/ddgo.md
---
# x ddgo

CLI do mecanismo de busca da Internet DuckDuckGo

## Exemplo

Exemplo: pesquisar informações sobre bash

```sh
x ddgo bash
```

Exemplo: obter os 10 melhores resultados de busca do bash

```sh
x ddgo --top 10 bash
```

Exemplo: resultados de busca do bash resumidos por IA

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

Exemplo: ver os resultados de busca em uma interface interativa

```sh
x ddgo dump --app linux commands
```
## Introdução

O módulo ddgo é uma ferramenta de CLI para o mecanismo de busca da internet DuckDuckGo

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ddgo dump](/pt-br/mod/ddgo/dump.md) | Pesquisar e ver resultados |
| [x ddgo --ai](/pt-br/mod/ddgo/--ai.md) | Usar IA para classificar as respostas mais relevantes e resumir o conteúdo correspondente |
| [x ddgo init](/pt-br/mod/ddgo/init.md) | Inicializar a configuração do proxy no modo interativo |
| [x ddgo --cfg](/pt-br/mod/ddgo/--cfg.md) | Gerenciar o proxy |
