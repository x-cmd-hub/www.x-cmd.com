---
url: /pt-br/mod/hash/assert.md
---
# x hash assert

Verifica o hash do arquivo em relação ao valor esperado (detecta o algoritmo automaticamente pelo comprimento). Mostra a correspondência ou divergência na saída de log. Retorna 0 se corresponder e 1 se não. "verify" é um alias de "assert".

## Uso

```sh
x hash assert|verify <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
