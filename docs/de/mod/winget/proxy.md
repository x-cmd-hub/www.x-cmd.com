---
url: /de/mod/winget/proxy.md
---
# x winget proxy

Den von winget verwendeten aktuellen Proxy anzeigen oder ändern

## Beispiele

Den von winget verwendeten Proxy festlegen

```sh
x winget proxy use http://127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist (höhere Priorität als use)

```sh
x winget proxy try http://127.0.0.1:8234
```

## Verwendung

```sh
x winget proxy
```