---
url: /pt-br/mod/dbnomics/provider.md
---
# x dbnomics provider

Consultar provedores de dados

## Exemplo

Exemplo: listar todos os provedores de dados

```sh
x dbnomics provider
```

Exemplo: limitar a 20 provedores

```sh
x dbnomics provider --limit 20
```

Exemplo: obter os detalhes do provedor BCE

```sh
x dbnomics provider ECB
```

## Uso

```sh
x dbnomics provider [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit` | Número de itens a retornar |
| `--offset` | Número de itens a ignorar |
