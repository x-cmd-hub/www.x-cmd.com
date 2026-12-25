---
url: /pt-pt/mod/humantime.md
---
# x humantime

Converte entre segundos e um formato de tempo legível.

Tem deteção automática do tipo de entrada (inteiros para formato legível, strings para segundos).

Usado frequentemente para calcular a expiração de caches, mostrar durações, etc.



Unidades de tempo: d(dias), h(horas), m(minutos), s(segundos)


::: tip **Modo automático**: introduz o tempo diretamente, o tipo é detetado automaticamente
- Inteiro (ex.: 3600) → formato legível (1h)
- String (ex.: 2h30m) → segundos (9000)



**Subcomandos explícitos**: fromsec, tosec, toms, in, auto

**Funções internas**: fromsec_, tosec_ (devolvem a variável x_, sem saída)



**Convenção de unidades**:
- d(dia) h(hora) m(minuto) s(segundo) — tudo em minúsculas; `m` é *sempre* minuto (exigido por `x sleep 1m`)
- o mês NÃO é suportado por `tosec_` — o mês é semântica de calendário (28/29/30/31 dias + 29 de fevereiro em ano bissexto); converter para segundos fixos seria mentira
- o ano (`y`) também NÃO é suportado por `tosec_`
- Para a decomposição de calendário usa `tovar__` (interna); o mês usa `mo` de 2 caracteres, **não** o `m`/`M` do strftime — o strftime é uma especificação de *formato* (`%m` = "dígito do mês de um instante"), não de *unidade* (`1m` = "duração de 1 mês"); pedir-lhe as letras emprestadas é um erro de categoria
:::


## Exemplos

Exemplo: converter 3600 segundos para formato legível (deteção automática)

```sh
x humantime 3600
```

Exemplo: converter 2h30m para segundos (deteção automática)

```sh
x humantime 2h30m
```

Exemplo: usar explicitamente o subcomando fromsec para converter

```sh
x humantime fromsec 86400
```

Exemplo: converter 1 dia 12 horas para segundos

```sh
x humantime tosec 1d12h
```

Exemplo: verificar se 240 segundos estão dentro de 5 minutos (saída 0 significa sim)

```sh
x humantime in 5m 240
```

Exemplo: usar o carimbo de data/hora atual quando não há argumentos (EPOCHSECONDS)

```sh
x humantime
```

Exemplo: aceita segundos fracionários (3661.5s = 1h1m1.5s)

```sh
x humantime 3661.5
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x humantime fromsec](/pt-pt/mod/humantime/fromsec.md) | Converter segundos para formato legível (ex.: 3600 → 1h) |
| [x humantime tosec](/pt-pt/mod/humantime/tosec.md) | Converter formato legível para segundos (inteiro por defeito, usa --decimal para decimal) |
| [x humantime toms](/pt-pt/mod/humantime/toms.md) | Converter formato legível para milissegundos (ex.: 2h30m → 9000000) |
| [x humantime in](/pt-pt/mod/humantime/in.md) | Verificar se os segundos informados estão dentro do intervalo de tempo especificado |
| [x humantime auto](/pt-pt/mod/humantime/auto.md) | Detetar automaticamente o tipo de entrada e converter (subcomando predefinido) |
