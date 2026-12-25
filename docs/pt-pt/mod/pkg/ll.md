---
url: /pt-pt/mod/pkg/ll.md
---
# x pkg ll

Lista todos os pacotes disponíveis na metadata

## Exemplos

Lista todos os pacotes disponíveis

```sh
x pkg ll
```

Emite todos os pacotes em formato CSV

```sh
x pkg ll --csv
```

Filtra os pacotes que correspondem a 'jq'

```sh
x pkg ll --filter jq
```

## Utilização

```sh
x pkg ll [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Emite a lista de pacotes em formato CSV |
| `--filter` | Filtra a lista de pacotes por palavra-chave (correspondência aproximada) |
