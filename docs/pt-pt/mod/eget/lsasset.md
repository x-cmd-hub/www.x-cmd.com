---
url: /pt-pt/mod/eget/lsasset.md
---
# x eget lsasset

Imprimir os assets de um release como JSON unificado (sem pipeline de seleção de assets)


::: tip Compartilha o caminho de obtenção de dados com `x eget download` (fallback para HTML em falha da API), mas pula a correspondência de manifesto e a pontuação de assets — JSON bruto do release.
Use-o para canalizar para `jq` / ferramentas do x-cmd, depurar o que o eget realmente enxerga ou deixar um script de nível mais alto fazer a filtragem personalizada.

Difere de `x eget html`: `html` pula a API e apenas faz scraping do HTML (diagnóstico), enquanto `lsasset` tenta a API primeiro e recorre — preferido para o uso diário.

O formato de saída é fixo em `{tag_name, assets:[{name, browser_download_url, size, digest}]}`, independentemente da origem (API ou HTML).
:::


## Exemplos

Listar todos os assets do release mais recente

```sh
x eget lsasset BurntSushi/ripgrep
```

Listar os assets de uma tag específica

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

Canalizar para jq para extrair os nomes de arquivo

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
| `-t`, `--tag` |  | Especificar a tag de versão do release |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--pre-release` | Permitir versões preliminares (somente quando --tag não é informado) |
