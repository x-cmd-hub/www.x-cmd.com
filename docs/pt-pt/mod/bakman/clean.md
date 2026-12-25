---
url: /pt-pt/mod/bakman/clean.md
---
# x bakman clean

Limpar backups antigos, mantendo os N mais recentes

## Exemplos

Exemplo: manter os 5 backups mais recentes (predefinição)

```sh
x bakman clean /path/to/config.json
```

Exemplo: personalizar para manter os 10 backups mais recentes

```sh
x bakman clean /path/to/config.json 10
```

## Utilização

```sh
x bakman clean <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro cujos backups vão ser limpos |
| `#2` | Número de backups a manter (predefinição: 5) |
