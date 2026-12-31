---
url: /pt-br/mod/bakman/clean.md
---
# x bakman clean

Limpar backups antigos, mantendo os N mais recentes

## Exemplo

Exemplo: manter os 5 backups mais recentes (padrão)

```sh
x bakman clean /path/to/config.json
```

Exemplo: manter personalizado os 10 backups mais recentes

```sh
x bakman clean /path/to/config.json 10
```

## Uso

```sh
x bakman clean <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo para limpar os backups |
| `#2` | Número de backups a manter (padrão: 5) |
