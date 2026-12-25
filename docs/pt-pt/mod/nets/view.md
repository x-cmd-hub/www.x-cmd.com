---
url: /pt-pt/mod/nets/view.md
---
# x nets view

Apresenta informações detalhadas de uma tabela especificada, com seleção interativa ou indicação direta do nome da tabela

## Exemplos

Iniciar o modo interativo e selecionar a tabela a visualizar

```sh
x nets view
```

Ver informações da tabela 'internet' (ligações TCP/UDP)

```sh
x nets view internet
```

Apresentar as informações da tabela 'route' em formato TSV

```sh
x nets view --tsv route
```

## Utilização

```sh
x nets view|v <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da tabela |
