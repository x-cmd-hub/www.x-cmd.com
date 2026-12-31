---
url: /pt-br/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Mostrar o status do serviço de gateway


::: tip Por padrão usa um formato de blocos amigável com Overview / Heartbeat / IM Connections / Cron Jobs.
Use `x claw status --yaml` para saída legível por máquina.
:::


## Exemplo

Cenário: Verificar rapidamente se o gateway está em execução e revisar as conexões de mensageria e o status do Agente

```sh
x claw status
```

Cenário: Emitir YAML para análise por script

```sh
x claw status --yaml
```

## Uso

```sh
x claw status [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yaml` | Emitir YAML legível por máquina (igual ao comportamento legado de x claw status) |
