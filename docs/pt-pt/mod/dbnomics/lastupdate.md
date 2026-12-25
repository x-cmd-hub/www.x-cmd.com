---
url: /pt-pt/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

Listar conjuntos de dados e providers atualizados recentemente

## Exemplos

Exemplo: listar as últimas atualizações

```sh
x dbnomics lastupdate
```

Exemplo: limitar a 50 conjuntos de dados

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Utilização

```sh
x dbnomics lastupdate [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--datasets-limit` | Número de conjuntos de dados a devolver (máx. 100) |
| `--datasets-offset` | Número de conjuntos de dados a ignorar |
| `--providers-limit` | Número de providers a devolver (máx. 100) |
| `--providers-offset` | Número de providers a ignorar |
