---
url: /pt-pt/mod/epoch/minus.md
---
# x epoch minus

Calcular a diferença entre timestamps, com saída legível opcional


::: tip
Quanto tempo demorou a minha tarefa? `start=$(x epoch ms)` no início, `x epoch minus "$start"` no fim; usa -H para o formato 1h30m
:::

::: tip
Comparar dois timestamps? `x epoch minus 1710000000 1700000000` dá a diferença diretamente
:::


## Exemplos

Exemplo: segundos desde esse timestamp até agora

```sh
x epoch minus 1710000000
```

Exemplo: diferença entre dois timestamps (10.000 segundos)

```sh
x epoch minus 1710000000 1700000000
```

Exemplo: apresentar a diferença de tempo no formato 1h30m

```sh
x epoch minus -H 1710000000
```

## Utilização

```sh
x epoch minus
```