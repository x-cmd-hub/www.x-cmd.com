---
url: /pt-pt/mod/epoch/day.md
---
# x epoch day

Número do dia inteiro atual (epoch/86400, estável no mesmo dia)

## Exemplos

Exemplo: número inteiro do dia atual

```sh
x epoch day
```

Exemplo: usar o número do dia como segmento de caminho (bom para ficheiros agrupados por dia)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Utilização

```sh
x epoch day|day_
```