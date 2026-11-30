---
url: /de/mod/feishu/--cfg.md
---
# x feishu --cfg

Feishu-Konfiguration verwalten


::: info
Anleitung zum Abrufen der Webhook-URL für den Feishu-Gruppenbot: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Beispiele

Webhook-URL für die Standardinitialisierung einrichten

```sh
x feishu --cfg webhook=<webhook_url>
```

## Verwendung

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `webhook=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Feishu-Konfiguration einstellen |
| [x feishu --cfg get](#x-feishu-cfg-get) | Feishu-Konfiguration ausgeben |


### x feishu --cfg set

Feishu-Konfiguration einstellen


- **Verwendung**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `webhook=` |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | Webhook-URL |


### x feishu --cfg set webhook=

Webhook-URL


- **Verwendung**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Feishu-Konfiguration ausgeben


- **Verwendung**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Konfigurationsschlüssel. Leer: alle ausgeben<br>`webhook` |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
