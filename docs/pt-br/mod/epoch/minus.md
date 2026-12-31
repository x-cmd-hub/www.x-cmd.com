---
url: /pt-br/mod/epoch/minus.md
---
# x epoch minus

Calcular a diferença entre carimbos de data/hora, com saída legível opcional


::: tip
Quanto tempo minha tarefa levou? `start=$(x epoch ms)` no início, `x epoch minus "$start"` no fim; use -H para o formato 1h30m
:::

::: tip
Comparar dois carimbos de data/hora? `x epoch minus 1710000000 1700000000` dá a diferença diretamente
:::


## Exemplo

Exemplo: segundos desse carimbo de data/hora até agora

```sh
x epoch minus 1710000000
```

Exemplo: diferença entre dois carimbos de data/hora (10.000 segundos)

```sh
x epoch minus 1710000000 1700000000
```

Exemplo: exibir a diferença de tempo no formato 1h30m

```sh
x epoch minus -H 1710000000
```

## Uso

```sh
x epoch minus
```