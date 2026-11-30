---
url: /es/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

Desconectar una o más plataformas IM y detener la escucha de mensajes. Admite varias plataformas a la vez.

## Ejemplos

Escenario: Desconectar temporalmente los grupos de WeChat, Telegram y Feishu manteniendo el servicio en ejecución

```sh
x claw disconnect weixin telegram feishu:groups
```

Escenario: Desconectar solo un grupo de Feishu concreto sin afectar a los demás

```sh
x claw disconnect feishu:oc_xxx
```

Escenario: Desconectar por completo todas las conexiones de WeChat

```sh
x claw disconnect weixin
```

## Uso

```sh
x claw disconnect <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Identificador de la plataforma de mensajería, se permiten varios. Mismo formato que connect: `im` o `im:chatid`.

    Si se omite chatid, se desconectan todas las conexiones de esa plataforma.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
