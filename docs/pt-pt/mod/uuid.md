---
url: /pt-pt/mod/uuid.md
---
# x uuid

Gera UUIDs (Identificadores Únicos Universais), incluindo os formatos UUIDv4 e UUIDv7. O UUIDv7 é ordenado por tempo (RFC 9562, 2024), oferecendo ordenação natural e melhor localidade de índice em banco de dados do que o UUIDv4.


::: tip
Este módulo foi extraído de `x rand uuid` (desde a v0.8.13); `x rand uuid` agora redireciona para `x uuid`
:::

::: tip
Use v4 (`x uuid get`) para aleatoriedade mais forte e ocultação do timestamp; use v7 para cenários ordenados como registro e ordenação
:::


## Exemplos

Exemplo: Gerar um UUID

```sh
x uuid
```

Exemplo: Gerar um UUID (usa primeiro o comando do sistema, com fallback para pv4)

```sh
x uuid get
```

Exemplo: Gerar um UUIDv7 (usa aleatoriedade de UUID do sistema com o timestamp v7 atual)

```sh
x uuid v7
```

Exemplo: Gerar um UUIDv4 (comando do sistema primeiro, com fallback para urandom)

```sh
x uuid v4
```

Exemplo: Extrair o timestamp em milissegundos de um UUIDv7

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x uuid get](/pt-pt/mod/uuid/get.md) | Gerar UUID (usa primeiro o comando uuid/uuidgen do sistema, com fallback para pv4) |
| [x uuid v4](/pt-pt/mod/uuid/v4.md) | Gerar UUIDv4 (usa primeiro o comando do sistema, com fallback para geração pura via urandom) |
| [x uuid pv4](/pt-pt/mod/uuid/pv4.md) | Geração pura de UUIDv4 (usa /dev/urandom, sem dependência de uuid/uuidgen do sistema) |
| [x uuid v7](/pt-pt/mod/uuid/v7.md) | Gerar UUIDv7 (formato ordenado por tempo da RFC 9562).

Prefere a aleatoriedade do UUID do sistema (/proc/sys/kernel/random/uuid ou uuid/uuidgen) com o timestamp v7 atual;

se não houver fonte de UUID do sistema, recorre à geração pura de UUIDv7 (pv7). |
| [x uuid pv7](/pt-pt/mod/uuid/pv7.md) | Geração pura de UUIDv7 (usa /dev/urandom, sem dependência de uuid/uuidgen do sistema) |
| [x uuid parsev7](/pt-pt/mod/uuid/parsev7.md) | Extrair o timestamp Unix em milissegundos codificado de uma string UUIDv7 |
