---
url: /pt-pt/mod/slash/ls.md
---
# x slash ls

Listar todos os slash commands registados

## Exemplos

Listar todos os slash commands

```sh
x slash ls
```

Saída em formato TSV

```sh
x slash ls --tsv
```

Apresentar apenas os nomes dos comandos

```sh
x slash ls --word
```

## Utilização

```sh
x slash ls [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tsv` | Saída em formato TSV |
| `--app` | Usar a interface de aplicação interativa |
| `--word` | Apresentar apenas os nomes dos comandos |
| `--advise` | Apresentar no formato name:desc para conclusão de comandos |
