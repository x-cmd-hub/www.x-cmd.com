---
url: /pt-br/mod/uptime.md
---
# x uptime

Comando `uptime` aprimorado com saída YAML estruturada.

Exibe o tempo de atividade do sistema, os usuários conectados e as cargas médias (1/5/15 min).

Suporta os backends nativos uptime, busybox e cosmo (para Windows).



As cargas médias indicam o quão ocupado está o sistema - o número de processos

aguardando a CPU ou a E/S. Os três valores mostram as tendências de curto prazo

(1 min), médio prazo (5 min) e longo prazo (15 min).


::: tip O Windows não possui uptime nativo. x uptime usa automaticamente o binário cosmo.
Use `x cosmo -h` para mais informações sobre o cosmo.
:::


## Exemplo

Mostrar tempo de atividade e carga em formato YAML (padrão)

```sh
x uptime
```

Mostrar a saída bruta do comando uptime

```sh
x uptime --raw
```

Exibir o tempo de atividade em segundos

```sh
x uptime get
```

Exibir os segundos de inatividade acumulados desde a inicialização (todos os núcleos)

```sh
x uptime idle
```

Mostrar tempo de atividade, contagem de núcleos e porcentagem de inatividade

```sh
x uptime summary
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x uptime get](/pt-br/mod/uptime/get.md) | Exibir o tempo de atividade do sistema em segundos |
| [x uptime get_](/pt-br/mod/uptime/get_.md) | Interface interna, retorna o tempo de atividade em segundos pela variável x_ |
| [x uptime idle](/pt-br/mod/uptime/idle.md) | Exibir os segundos de inatividade acumulados desde a inicialização (todos os núcleos) |
| [x uptime idle_](/pt-br/mod/uptime/idle_.md) | Interface interna, retorna os segundos de inatividade pela variável x_ |
| [x uptime summary](/pt-br/mod/uptime/summary.md) | Mostrar tempo de atividade do sistema, contagem de núcleos de CPU e porcentagem de inatividade |
