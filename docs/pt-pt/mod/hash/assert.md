---
url: /pt-pt/mod/hash/assert.md
---
# x hash assert

Verifica o hash do ficheiro em relação ao valor esperado (deteta automaticamente o algoritmo pelo comprimento). Mostra a correspondência ou divergência na saída de log. Devolve 0 se corresponder e 1 se não. "verify" é um alias de "assert".

## Utilização

```sh
x hash assert|verify <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
