---
url: /pt-pt/mod/eget/lsasset.md
---
# x eget lsasset

Imprimir os assets de uma release como JSON unificado (sem pipeline de seleção de assets)


::: tip Partilha o caminho de obtenção de dados com `x eget download` (fallback para HTML em caso de falha da API), mas salta a correspondência de manifesto e a pontuação de assets — JSON em bruto da release.
Usa-o para canalizar para `jq` / ferramentas do x-cmd, depurar o que o eget realmente vê ou deixar um script de nível mais alto fazer a filtragem personalizada.

Difere de `x eget html`: `html` salta a API e apenas faz scraping do HTML (diagnóstico), enquanto `lsasset` tenta primeiro a API e só depois recorre ao HTML — preferível para o uso diário.

O formato de saída é fixo em `{tag_name, assets:[{name, browser_download_url, size, digest}]}`, independentemente da origem (API ou HTML).
:::


## Exemplos

Listar todos os assets da release mais recente

```sh
x eget lsasset BurntSushi/ripgrep
```

Listar os assets de uma tag específica

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

Canalizar para jq para extrair os nomes dos ficheiros

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Utilização

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar a tag de versão da release |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--pre-release` | Permitir versões preliminares (apenas quando --tag não é indicado) |
