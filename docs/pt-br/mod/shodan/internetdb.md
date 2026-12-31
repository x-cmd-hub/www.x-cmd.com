---
url: /pt-br/mod/shodan/internetdb.md
---
# x shodan internetdb

Consultar informações de um endereço IP na base de dados de rede do Shodan

## Exemplo

Obter informações sobre o IP público do host atual

```sh
x shodan idb
```

Obter informações sobre 8.8.8.8

```sh
x shodan idb 8.8.8.8
```

## Uso

```sh
x shodan internetdb|idb <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Forneça um IP. Se nenhum IP for fornecido, o programa usará automaticamente `x shodan ip` para obter o IP externo do host atual e realizar a consulta. |
