---
url: /pt-pt/mod/cron/match.md
---
# x cron match

Testar se um horário corresponde a um padrão cron (usa a hora atual por defeito)


::: tip
Testa a tua expressão cron com match antes de a adicionares como tarefa
:::


## Utilização

```sh
x cron match <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão de tempo cron |
| `#2` | Horário a testar (formato: min hora dia mês dia da semana), por defeito a hora atual |
