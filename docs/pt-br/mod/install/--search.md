---
url: /pt-br/mod/install/--search.md
---
# x install --search

[EXPERIMENTAL] Pesquisar software e habilidades em várias fontes de pacotes e plataformas de habilidades

## Exemplo

Pesquisar em todas as fontes o software e as habilidades que correspondem a "ppt"

```sh
x install --search ppt
```

Pesquisar software relacionado a PDF apenas nas fontes de pacotes

```sh
x install --search --package pdf
```

Pesquisar habilidades de PPT apenas nas plataformas de habilidades

```sh
x install --search --skill ppt
```

Pesquisar e emitir os resultados no formato JSON

```sh
x install --search --json ppt
```

## Uso

```sh
x install --search [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave da busca |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--package` | Pesquisar apenas nas fontes de pacotes (apt, brew, pixi, npm, etc.) |
| `--skill` | Pesquisar apenas nas plataformas de habilidades (skills.sh, clawhub.ai, etc.) |
| `--json` | Saída no formato JSON (para agentes de IA) |
| `--tsv` | Saída no formato TSV |
| `--csv` | Saída no formato CSV |
