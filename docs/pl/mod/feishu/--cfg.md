---
url: /pl/mod/feishu/--cfg.md
---
# x feishu --cfg

Zarządzanie konfiguracją Feishu


::: info
Instrukcje uzyskania adresu URL webhooka bota grupowego Feishu: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Przykłady

Skonfiguruj adres URL webhooka dla domyślnej inicjalizacji

```sh
x feishu --cfg webhook=<webhook_url>
```

## Użycie

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | `webhook=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Skonfiguruj ustawienia Feishu |
| [x feishu --cfg get](#x-feishu-cfg-get) | Wyświetl konfigurację Feishu |


### x feishu --cfg set

Skonfiguruj ustawienia Feishu


- **Użycie**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `webhook=` |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | Adres URL webhooka |


### x feishu --cfg set webhook=

Adres URL webhooka


- **Użycie**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Wyświetl konfigurację Feishu


- **Użycie**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz konfiguracji. Puste wyświetla wszystkie<br>`webhook` |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
