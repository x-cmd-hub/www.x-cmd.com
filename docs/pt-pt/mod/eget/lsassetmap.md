---
url: /pt-pt/mod/eget/lsassetmap.md
---
# x eget lsassetmap

Imprimir o melhor candidato de cada plataforma como TSV (diagnóstico independente — não altera a seleção da descarga)


::: tip O mesmo JSON de release de `x eget lsasset`, mas emite apenas 6 linhas (darwin/linux/win × arm64/amd64), uma por plataforma, com o que o «eget escolheria nessa plataforma». Os slots vazios significam que nenhum asset dessa plataforma superou o limiar de pontuação.
Difere de `lsasset`: lsasset lista cada asset em bruto; lsassetmap lista o melhor por plataforma. A seleção de assets em `resolve` / `download` / `use` / `snap` não é afetada — é um diagnóstico apenas de leitura.

Caso de uso: quando a melhor pontuação da plataforma atual está suspeitamente baixa (mal passa de 5), verifica se as outras são muito mais altas — sinal de `--system` incorreto ou de uma lacuna do fornecedor.
:::


## Exemplos

Ver o melhor asset do ripgrep em 6 plataformas

```sh
x eget lsassetmap BurntSushi/ripgrep
```

Identificar as plataformas para as quais o h5i não tem asset

```sh
x eget lsassetmap h5i-dev/h5i
```

Mapa de 6 plataformas para uma tag específica

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Utilização

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar a tag de versão da release |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--pre-release` | Permitir versões preliminares (apenas quando --tag não é indicado) |
