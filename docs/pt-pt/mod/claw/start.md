---
url: /pt-pt/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

Iniciar o serviço em segundo plano do x claw


::: tip Inicia apenas o daemon x-claw-service; nenhuma plataforma de mensagens é conectada automaticamente.
Após o arranque, conecta uma plataforma com `x claw connect <im>`, por exemplo:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Se houver conversas de mensagens ativas, o heartbeat do serviço mantém-nas conectadas.



    Caso contrário, será registada uma plataforma pronta recomendada.
:::


## Exemplos

Cenário: Iniciar o serviço em segundo plano do claw

```sh
x claw start
```

Cenário: Conectar o WeChat manualmente após iniciar o serviço

```sh
x claw connect weixin
```

Cenário: Conectar manualmente todos os grupos do Feishu após iniciar o serviço

```sh
x claw connect feishu:groups
```

## Utilização

```sh
x claw start
```