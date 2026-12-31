---
url: /pt-br/mod/cron/match.md
---
# x cron match

Testar se um horário corresponde a um padrão cron (usa a hora atual por padrão)


::: tip
Teste sua expressão cron com match antes de adicioná-la como tarefa
:::


## Uso

```sh
x cron match <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão de tempo cron |
| `#2` | Horário a testar (formato: min hora dia mês dia da semana), por padrão a hora atual |
