---
url: /pt-pt/mod/hash/match.md
---
# x hash match

Comparar o hash do ficheiro com o valor esperado silenciosamente (para scripts). Devolve 0 se corresponder, 1 se não e 2 se o algoritmo for desconhecido. Sem saída.

## Utilização

```sh
x hash match <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
