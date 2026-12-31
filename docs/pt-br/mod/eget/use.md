---
url: /pt-br/mod/eget/use.md
---
# x eget use

Instalar o binário em ~/.local/bin


::: tip
Não é preciso usar snap antes — baixa e instala automaticamente. Usa o cache do snap quando disponível.
:::


## Exemplo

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

Instalar em um diretório personalizado

```sh
x eget use --to /usr/local/bin cli/cli
```

Sobrescrever o binário existente

```sh
x eget use --force fzf
```

## Uso

```sh
x eget use [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--to` |  | Diretório de destino (padrão ~/.local/bin) |
| `-t`, `--tag` |  | Especificar a tag de versão da release |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--force` | Sobrescrever o arquivo existente |
