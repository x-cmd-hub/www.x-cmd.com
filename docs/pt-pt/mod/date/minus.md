---
url: /pt-pt/mod/date/minus.md
---
# x date minus

Calcula a diferença entre dois horários (saída em segundos, duração legível ou dias); aceita segundos de época ou strings de data; com um único argumento calcula a distância até agora

## Utilização

```sh
x date minus <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Primeiro horário (segundos de época ou string de data) |
| `#2` | Segundo horário (opcional, hora atual por defeito) |
| `#3` | Modificadores: --human apresenta 1d2h3m4s, --day arredonda para dias (afastando-se de zero) |
