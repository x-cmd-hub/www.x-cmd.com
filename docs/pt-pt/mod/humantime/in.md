---
url: /pt-pt/mod/humantime/in.md
---
# x humantime in

Verificar se os segundos informados estão dentro do intervalo de tempo especificado

## Exemplos

Exemplo: 240s está dentro de 5m? (sim, devolve 0)

```sh
x humantime in 5m 240
```

Exemplo: verificar em lote vários segundos dentro de 1 hora

```sh
x humantime in 1h 3600 1800 900
```

## Utilização

```sh
x humantime in <#1> <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo de tempo (ex.: 5m, 1h, 1d) |
| `#n` | Segundos a verificar (são permitidos vários, todos têm de passar) |
