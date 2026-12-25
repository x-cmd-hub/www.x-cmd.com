---
url: /pt-pt/mod/weixin/--cfg.md
---
# x weixin --cfg

Gestão da configuração do WeChat


::: info
Configuração do bot do WeChat iLink. Após o login por código QR precisas de bot_token, bot_id e user_id.
:::


## Exemplos

Definir a configuração do bot

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Utilização

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | Definir a configuração do WeChat |
| [x weixin --cfg get](#x-weixin-cfg-get) | Mostrar a configuração do WeChat |


### x weixin --cfg set

Definir a configuração do WeChat


- **Utilização**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | Token do bot (obtido no login por código QR) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | ID do bot (obtido no login por código QR) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | ID de utilizador (obtido no login por código QR) |


### x weixin --cfg set bot_token=

Token do bot (obtido no login por código QR)


- **Utilização**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

ID do bot (obtido no login por código QR)


- **Utilização**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

ID de utilizador (obtido no login por código QR)


- **Utilização**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

Mostrar a configuração do WeChat


- **Utilização**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave de configuração. Vazia = mostrar todas<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
