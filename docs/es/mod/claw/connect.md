---
url: /es/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Conectar a una o más plataformas IM y activar el canal de escucha de mensajes. Admite varias plataformas a la vez.


::: tip
Asegura automáticamente que el servicio en segundo plano del IM correspondiente esté iniciado antes de conectar. El servicio en segundo plano se inicia automáticamente al conectar y se detiene al desconectar.
:::

::: tip
Al conectar con un grupo de Feishu, el chatid es el ID del grupo que empieza por oc_. Usa `x feishu group ls` para listar los grupos disponibles y sus IDs. Asegúrate de que la app de Feishu esté configurada primero (x feishu init).
:::

::: tip
Ver las conexiones activas con `x claw connect --ls`
:::


## Ejemplos

Escenario: Una vez que el servicio está en marcha, conectar WeChat, Telegram y todos los grupos de Feishu a la vez

```sh
x claw connect weixin telegram feishu:groups
```

Escenario: Conectar a un grupo de Feishu concreto bajo demanda (por ejemplo, para una discusión concreta)

```sh
x claw connect feishu:oc_xxx
```

Escenario: Conectar solo WeChat, adecuado para configuraciones de una sola plataforma

```sh
x claw connect weixin
```

Escenario: Comprobar qué conexiones de IM están activas actualmente

```sh
x claw connect --ls
```

## Uso

```sh
x claw connect [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Identificador de plataforma IM, se permiten varios. El formato es `im` o `im:chatid`.
weixin, telegram, qywx se pueden usar directamente; feishu requiere chatid, por ejemplo `feishu:groups` o `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ls` | Lista las conexiones activadas actualmente |
