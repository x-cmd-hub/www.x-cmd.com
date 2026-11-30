---
url: /de/mod/weixin/--cfg.md
---
# x weixin --cfg

WeChat-Konfigurationsverwaltung


::: info
Konfiguration des WeChat-iLink-Bots. Nach der Anmeldung per QR-Code werden bot_token, bot_id und user_id benötigt.
:::


## Beispiele

Bot-Konfiguration festlegen

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Verwendung

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | WeChat-Konfiguration festlegen |
| [x weixin --cfg get](#x-weixin-cfg-get) | WeChat-Konfiguration ausgeben |


### x weixin --cfg set

WeChat-Konfiguration festlegen


- **Verwendung**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | Bot-Token (aus der QR-Code-Anmeldung) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | Bot-ID (aus der QR-Code-Anmeldung) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | Benutzer-ID (aus der QR-Code-Anmeldung) |


### x weixin --cfg set bot_token=

Bot-Token (aus der QR-Code-Anmeldung)


- **Verwendung**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

Bot-ID (aus der QR-Code-Anmeldung)


- **Verwendung**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

Benutzer-ID (aus der QR-Code-Anmeldung)


- **Verwendung**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

WeChat-Konfiguration ausgeben


- **Verwendung**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Konfigurationsschlüssel. Leer = alle ausgeben<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
