---
url: /pt-br/mod/slash/ls.md
---
# x slash ls

Listar todos os slash commands registrados

## Exemplo

Listar todos os slash commands

```sh
x slash ls
```

Saída em formato TSV

```sh
x slash ls --tsv
```

Exibir apenas os nomes dos comandos

```sh
x slash ls --word
```

## Uso

```sh
x slash ls [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--tsv` | Saída em formato TSV |
| `--app` | Usar a interface de aplicativo interativa |
| `--word` | Exibir apenas os nomes dos comandos |
| `--advise` | Exibir no formato name:desc para preenchimento de comandos |
