---
url: /pt-pt/mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Mostrar o log do serviço de gateway (ordenado cronologicamente)


::: tip Os registos incluem o processamento de mensagens e os registos de batimento cardíaco de todas as plataformas IM.
Por omissão são mostradas as últimas 50 entradas de registo e depois segue-se a saída em direto.

São suportadas entradas de várias linhas (por ex., saída do Agente).

Os registos de depuração `D|claw:` estão ocultados por omissão; usa --debug para os mostrar.

Os registos de batimento cardíaco têm o prefixo [HB] para fácil identificação.
:::


## Exemplos

Cenário: ver as últimas 50 entradas de registo em tempo real para diagnosticar problemas recentes de processamento de mensagens ou de batimento cardíaco

```sh
x claw log
```

Cenário: ver os registos dos últimos 30 minutos

```sh
x claw log --since 30m
```

Cenário: ver as últimas 100 entradas de registo

```sh
x claw log --last 100
```

Cenário: ver o histórico completo de registos

```sh
x claw log --all
```

Cenário: ver os registos completos, incluindo as informações de depuração do claw

```sh
x claw log --debug
```

## Utilização

```sh
x claw log [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--since` |  | Mostrar os registos desde o momento indicado |
| `--last` |  | Mostrar apenas as últimas N entradas de registo de primeiro nível |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Apresentar o histórico completo (por omissão são mostradas as últimas 50 entradas) |
| `--debug` | Mostrar os registos de depuração do módulo claw (ocultados por omissão) |
