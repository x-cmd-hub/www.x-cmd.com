---
url: /pt-br/mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Mostrar o log do serviço de gateway (ordenado por linha do tempo)


::: tip Os logs incluem o processamento de mensagens e os registros de heartbeat de todas as plataformas IM.
Por padrão são mostradas as últimas 50 entradas de log e depois se acompanha a saída ao vivo.

São suportadas entradas de várias linhas (por ex., saída do Agente).

Os logs de depuração `D|claw:` estão ocultados por padrão; use --debug para mostrá-los.

Os registros de heartbeat têm o prefixo [HB] para fácil identificação.
:::


## Exemplo

Cenário: ver as últimas 50 entradas de log em tempo real para diagnosticar problemas recentes de processamento de mensagens ou de heartbeat

```sh
x claw log
```

Cenário: ver os logs dos últimos 30 minutos

```sh
x claw log --since 30m
```

Cenário: ver as últimas 100 entradas de log

```sh
x claw log --last 100
```

Cenário: ver o histórico completo de logs

```sh
x claw log --all
```

Cenário: ver os logs completos, incluindo as informações de depuração do claw

```sh
x claw log --debug
```

## Uso

```sh
x claw log [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--since` |  | Mostrar os logs desde o momento indicado |
| `--last` |  | Mostrar apenas as últimas N entradas de log de primeiro nível |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--all` | Exibir o histórico completo (por omissão são mostradas as últimas 50 entradas) |
| `--debug` | Mostrar os logs de depuração do módulo claw (ocultados por padrão) |
