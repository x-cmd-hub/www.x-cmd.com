---
url: /de/mod/apk/proxy.md
---
# x apk proxy

Den aktuell von apk verwendeten Proxy anzeigen oder ändern

## Beispiele

Den von apk verwendeten Proxy festlegen

```sh
x apk proxy use http://127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist (höhere Priorität als use)

```sh
x apk proxy try http://127.0.0.1:8234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Den von apk verwendeten Proxy festlegen |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Den von apk verwendeten Proxy deaktivieren |
| [x apk proxy try](#x-apk-proxy-try) | Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist |
| [x apk proxy untry](#x-apk-proxy-untry) | Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist |
| [x apk proxy run](#x-apk-proxy-run) | Den Code des Proxys ausführen |


### x apk proxy use

Den von apk verwendeten Proxy festlegen


- **Verwendung**:

```sh
x apk proxy use
```

### x apk proxy unuse

Den von apk verwendeten Proxy deaktivieren


- **Verwendung**:

```sh
x apk proxy unuse
```

### x apk proxy try

Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x apk proxy try
```

### x apk proxy untry

Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x apk proxy untry
```

### x apk proxy run

Den Code des Proxys ausführen


- **Verwendung**:

```sh
x apk proxy run
```