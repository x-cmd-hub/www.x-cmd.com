---
url: /pt-pt/mod/eget/html.md
---
# x eget html

Extrair o HTML da página de releases do GitHub para obter informações da release (alternativa quando a API está limitada)


::: tip Quando o api.github.com está limitado (quota de 60 req/hr sem autenticação esgotada), os caminhos download / use / snap recorrem automaticamente a este caminho de scraping de HTML.
`x eget html <repo>` invoca o scraper diretamente, sem passar pela API — prático para diagnosticar o que o eget realmente vê quando está limitado.

Replica o comando da comunidade `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`, mas ancora owner/repo no padrão para evitar correspondências erradas em páginas com vários repositórios.

A saída é um objeto JSON com o mesmo formato `{tag_name, assets[]}` do caminho da API; digest fica vazio e size é 0 (a página HTML não os expõe).
:::


## Exemplos

Extrair a release mais recente (sem API)

```sh
x eget html ljh-sh/zhhz
```

Extrair uma tag específica

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Utilização

```sh
x eget html [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar a tag de versão da release |
