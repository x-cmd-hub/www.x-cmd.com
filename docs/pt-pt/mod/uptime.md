---
url: /pt-pt/mod/uptime.md
---
# x uptime

Comando `uptime` melhorado com saída YAML estruturada.

Apresenta o tempo de atividade do sistema, os utilizadores ligados e as cargas médias (1/5/15 min).

Tem suporte aos backends nativos uptime, busybox e cosmo (para Windows).



As cargas médias indicam o quão ocupado está o sistema - o número de processos

à espera da CPU ou de E/S. Os três valores mostram as tendências de curto prazo

(1 min), médio prazo (5 min) e longo prazo (15 min).


::: tip O Windows não tem um uptime nativo. O x uptime usa automaticamente o binário cosmo.
Usa `x cosmo -h` para mais informações sobre o cosmo.
:::


## Exemplos

Mostrar tempo de atividade e carga em formato YAML (predefinição)

```sh
x uptime
```

Mostrar a saída em bruto do comando uptime

```sh
x uptime --raw
```

Apresentar o tempo de atividade em segundos

```sh
x uptime get
```

Apresentar os segundos de inatividade acumulados desde o arranque (todos os núcleos)

```sh
x uptime idle
```

Mostrar tempo de atividade, contagem de núcleos e percentagem de inatividade

```sh
x uptime summary
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x uptime get](/pt-pt/mod/uptime/get.md) | Mostrar o tempo de atividade do sistema em segundos |
| [x uptime get_](/pt-pt/mod/uptime/get_.md) | Interface interna, devolve o tempo de atividade em segundos através da variável x_ |
| [x uptime idle](/pt-pt/mod/uptime/idle.md) | Apresentar os segundos de inatividade acumulados desde o arranque (todos os núcleos) |
| [x uptime idle_](/pt-pt/mod/uptime/idle_.md) | Interface interna, devolve os segundos de inatividade através da variável x_ |
| [x uptime summary](/pt-pt/mod/uptime/summary.md) | Mostrar tempo de atividade do sistema, contagem de núcleos de CPU e percentagem de inatividade |
