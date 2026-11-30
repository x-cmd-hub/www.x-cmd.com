---
url: /es/mod/weixin/--cfg.md
---
# x weixin --cfg

Gestión de la configuración de WeChat


::: info
Configuración del bot de WeChat iLink. Tras el inicio de sesión por código QR necesitas bot_token, bot_id y user_id.
:::


## Ejemplos

Establecer la configuración del bot

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Uso

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | Establecer la configuración de WeChat |
| [x weixin --cfg get](#x-weixin-cfg-get) | Mostrar la configuración de WeChat |


### x weixin --cfg set

Establecer la configuración de WeChat


- **Uso**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | Token del bot (obtenido con el inicio de sesión por código QR) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | ID del bot (obtenido con el inicio de sesión por código QR) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | ID de usuario (obtenido con el inicio de sesión por código QR) |


### x weixin --cfg set bot_token=

Token del bot (obtenido con el inicio de sesión por código QR)


- **Uso**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

ID del bot (obtenido con el inicio de sesión por código QR)


- **Uso**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

ID de usuario (obtenido con el inicio de sesión por código QR)


- **Uso**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

Mostrar la configuración de WeChat


- **Uso**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Clave de configuración. Vacía = mostrar todas<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
