---
url: /pt-br/mod/pkg/ll.md
---
# x pkg ll

Liste todos os pacotes disponíveis nos metadados

## Exemplo

Liste todos os pacotes disponíveis

```sh
x pkg ll
```

Emita todos os pacotes em formato CSV

```sh
x pkg ll --csv
```

Filtre os pacotes que correspondem a 'jq'

```sh
x pkg ll --filter jq
```

## Uso

```sh
x pkg ll [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--csv` | Emite a lista de pacotes em formato CSV |
| `--filter` | Filtra a lista de pacotes por palavra-chave (correspondência aproximada) |
