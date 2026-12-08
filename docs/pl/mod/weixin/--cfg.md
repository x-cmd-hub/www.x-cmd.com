---
url: /pl/mod/weixin/--cfg.md
---
# x weixin --cfg

Zarządzanie konfiguracją WeChat


::: info
Konfiguracja bota WeChat iLink. Po zalogowaniu kodem QR potrzebne są bot_token, bot_id i user_id.
:::


## Przykłady

Ustaw konfigurację bota

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Użycie

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | Ustaw konfigurację WeChat |
| [x weixin --cfg get](#x-weixin-cfg-get) | Wyświetl konfigurację WeChat |


### x weixin --cfg set

Ustaw konfigurację WeChat


- **Użycie**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | Token bota (z logowania kodem QR) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | ID bota (z logowania kodem QR) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | ID użytkownika (z logowania kodem QR) |


### x weixin --cfg set bot_token=

Token bota (z logowania kodem QR)


- **Użycie**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

ID bota (z logowania kodem QR)


- **Użycie**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

ID użytkownika (z logowania kodem QR)


- **Użycie**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

Wyświetl konfigurację WeChat


- **Użycie**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz konfiguracji. Pusty = wypisz wszystkie<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
