---
url: /pt-pt/mod/shodan/internetdb.md
---
# x shodan internetdb

Consultar informações de um endereço IP na base de dados de rede do Shodan

## Exemplos

Obter informações sobre o IP público do host atual

```sh
x shodan idb
```

Obter informações sobre 8.8.8.8

```sh
x shodan idb 8.8.8.8
```

## Utilização

```sh
x shodan internetdb|idb <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fornece um IP. Se nenhum IP for fornecido, o programa usará automaticamente `x shodan ip` para obter o IP externo do host atual e realizar a consulta. |
