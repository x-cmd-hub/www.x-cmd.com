---
url: /pt-br/mod/humantime/in.md
---
# x humantime in

Verificar se os segundos informados estão dentro do intervalo de tempo especificado

## Exemplo

Exemplo: 240s está dentro de 5m? (sim, retorna 0)

```sh
x humantime in 5m 240
```

Exemplo: verificar em lote vários segundos dentro de 1 hora

```sh
x humantime in 1h 3600 1800 900
```

## Uso

```sh
x humantime in <#1> <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo de tempo (ex.: 5m, 1h, 1d) |
| `#n` | Segundos a verificar (vários permitidos, todos devem passar) |
