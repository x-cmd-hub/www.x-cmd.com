---
url: /pt-pt/mod/rand.md
---
# x rand

Gerar dados aleatórios, incluindo UUIDs, inteiros, vírgula flutuante, strings, endereços de e-mail, endereços IP, etc.

## Exemplos

Exemplo: gerar um número inteiro aleatório entre 0 e 32767

```sh
x rand
```

Exemplo: gerar um número inteiro aleatório entre 0 e 32767

```sh
x rand int
```

Exemplo: gerar um número inteiro aleatório entre 1 e 100

```sh
x rand int 1 100
```

Exemplo: gerar um número de vírgula flutuante aleatório entre 0 e 100 com 4 casas decimais

```sh
x rand float 0 100 4
```

Exemplo: gerar 6 dígitos aleatórios

```sh
x rand digit 6
```

Exemplo: gerar um UUID

```sh
x rand uuid
```

Exemplo: gerar um identificador único no formato UUIDv7

```sh
x rand uuidv7
```

Exemplo: gerar uma string aleatória de 16 caracteres

```sh
x rand string 16
```

Exemplo: gerar 5 strings aleatórias de 8 caracteres

```sh
x rand string 8 5
```

Exemplo: gerar uma string alfabética aleatória de 10 caracteres

```sh
x rand alpha 10
```

Exemplo: gerar uma string alfanumérica aleatória de 12 caracteres

```sh
x rand alphanum 12
```

Exemplo: gerar 8 letras minúsculas aleatórias

```sh
x rand lower 8
```

Exemplo: gerar 8 letras maiúsculas aleatórias

```sh
x rand upper 8
```

Exemplo: gerar um endereço de e-mail aleatório

```sh
x rand email
```

Exemplo: gerar 5 endereços de e-mail aleatórios

```sh
x rand email 5
```

Exemplo: gerar um endereço IP aleatório

```sh
x rand ip
```

Exemplo: gerar 10 endereços IP aleatórios

```sh
x rand ip 10
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x rand uuid](/pt-pt/mod/rand/uuid.md) | Gerar UUID (Identificador Universal Único) |
| [x rand uuidv7](/pt-pt/mod/rand/uuidv7.md) | Gerar um identificador único no formato UUIDv7 |
| [x rand int](/pt-pt/mod/rand/int.md) | Gerar um número inteiro aleatório no intervalo especificado |
| [x rand float](/pt-pt/mod/rand/float.md) | Gerar um número de vírgula flutuante aleatório no intervalo especificado |
| [x rand decimal](/pt-pt/mod/rand/decimal.md) | Gerar um número decimal aleatório entre 0 e 1 |
| [x rand digit](/pt-pt/mod/rand/digit.md) | Gerar uma string de dígitos aleatória com o comprimento especificado |
| [x rand string](/pt-pt/mod/rand/string.md) | Gerar uma string aleatória (incluindo letras, números e carateres especiais) |
| [x rand alpha](/pt-pt/mod/rand/alpha.md) | Gerar uma string alfabética aleatória |
| [x rand alphanum](/pt-pt/mod/rand/alphanum.md) | Gerar uma string alfanumérica aleatória |
| [x rand lower](/pt-pt/mod/rand/lower.md) | Gerar uma string alfabética aleatória em minúsculas |
| [x rand upper](/pt-pt/mod/rand/upper.md) | Gerar uma string alfabética aleatória em maiúsculas |
| [x rand email](/pt-pt/mod/rand/email.md) | Gerar um endereço de e-mail aleatório |
| [x rand ip](/pt-pt/mod/rand/ip.md) | Gerar um endereço IPv4 aleatório |
