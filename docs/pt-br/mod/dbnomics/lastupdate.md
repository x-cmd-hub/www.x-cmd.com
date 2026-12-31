---
url: /pt-br/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

Listar conjuntos de dados e provedores atualizados recentemente

## Exemplo

Exemplo: listar as últimas atualizações

```sh
x dbnomics lastupdate
```

Exemplo: limitar a 50 conjuntos de dados

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Uso

```sh
x dbnomics lastupdate [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--datasets-limit` | Número de conjuntos de dados a retornar (máx. 100) |
| `--datasets-offset` | Número de conjuntos de dados a ignorar |
| `--providers-limit` | Número de provedores a retornar (máx. 100) |
| `--providers-offset` | Número de provedores a ignorar |
