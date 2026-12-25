---
url: /pt-pt/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Mostrar o estado do serviço de gateway


::: tip Por defeito, usa um formato de blocos amigável com Overview / Heartbeat / IM Connections / Cron Jobs.
Usa `x claw status --yaml` para uma saída legível por máquina.
:::


## Exemplos

Cenário: Verificar rapidamente se o gateway está em execução e rever as ligações de mensagens e o estado do Agente

```sh
x claw status
```

Cenário: Emitir YAML para análise por script

```sh
x claw status --yaml
```

## Utilização

```sh
x claw status [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yaml` | Emitir YAML legível por máquina (igual ao comportamento antigo de x claw status) |
