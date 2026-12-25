---
url: /pt-pt/mod/eget/use.md
---
# x eget use

Instalar o binário em ~/.local/bin


::: tip
Não é preciso usar snap antes — descarrega e instala automaticamente. Usa a cache do snap quando disponível.
:::


## Exemplos

Instalar apenas pelo nome (resolve automaticamente para jqlang/jq)

```sh
x eget use jq
```

Instalar por proprietário/repositório

```sh
x eget use BurntSushi/ripgrep
```

Instalar uma versão específica

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

Instalar num diretório personalizado

```sh
x eget use --to /usr/local/bin cli/cli
```

Substituir o binário existente

```sh
x eget use --force fzf
```

## Utilização

```sh
x eget use [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--to` |  | Diretório de destino (predefinição ~/.local/bin) |
| `-t`, `--tag` |  | Especificar a tag de versão da release |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--force` | Substituir o ficheiro existente |
