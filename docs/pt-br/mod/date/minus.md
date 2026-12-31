---
url: /pt-br/mod/date/minus.md
---
# x date minus

Calcule a diferença entre dois horários (saída em segundos, duração legível ou dias); aceita segundos de época ou strings de data; com um único argumento calcula a distância até agora

## Uso

```sh
x date minus <#1> <#2> <#3>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Primeiro horário (segundos de época ou string de data) |
| `#2` | Segundo horário (opcional, hora atual por padrão) |
| `#3` | Modificadores: --human exibe 1d2h3m4s, --day arredonda para dias (afastando-se de zero) |
