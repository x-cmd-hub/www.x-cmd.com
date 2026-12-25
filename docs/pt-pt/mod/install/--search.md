---
url: /pt-pt/mod/install/--search.md
---
# x install --search

[EXPERIMENTAL] Pesquisar software e competências em várias fontes de pacotes e plataformas de competências

## Exemplos

Pesquisar em todas as fontes o software e as competências que correspondem a "ppt"

```sh
x install --search ppt
```

Pesquisar software relacionado com PDF apenas nas fontes de pacotes

```sh
x install --search --package pdf
```

Pesquisar competências de PPT apenas nas plataformas de competências

```sh
x install --search --skill ppt
```

Pesquisar e emitir os resultados no formato JSON

```sh
x install --search --json ppt
```

## Utilização

```sh
x install --search [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave da pesquisa |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--package` | Pesquisar apenas nas fontes de pacotes (apt, brew, pixi, npm, etc.) |
| `--skill` | Pesquisar apenas nas plataformas de competências (skills.sh, clawhub.ai, etc.) |
| `--json` | Saída no formato JSON (para agentes de IA) |
| `--tsv` | Saída no formato TSV |
| `--csv` | Saída no formato CSV |
