---
url: /es/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

Iniciar el servicio en segundo plano de x claw


::: tip Inicia solo el demonio x-claw-service; no se conecta ninguna plataforma de mensajería automáticamente.
Tras el inicio, conecta una plataforma con `x claw connect <im>`, por ejemplo:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Si existen chats de mensajería activos, el latido del servicio los mantendrá conectados.



    De lo contrario, se registrará una plataforma lista recomendada.
:::


## Ejemplos

Escenario: Iniciar el servicio en segundo plano de claw

```sh
x claw start
```

Escenario: Conectar WeChat manualmente después de iniciar el servicio

```sh
x claw connect weixin
```

Escenario: Conectar manualmente todos los grupos de Feishu después de iniciar el servicio

```sh
x claw connect feishu:groups
```

## Uso

```sh
x claw start
```