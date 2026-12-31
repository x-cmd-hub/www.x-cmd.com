---
url: /pt-br/mod/hash/match.md
---
# x hash match

Comparar o hash do arquivo com o valor esperado silenciosamente (para scripts). Retorna 0 se corresponder, 1 se não e 2 se o algoritmo for desconhecido. Sem saída.

## Uso

```sh
x hash match <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
