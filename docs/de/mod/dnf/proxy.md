---
url: /de/mod/dnf/proxy.md
---
# x dnf proxy

Den aktuell von dnf verwendeten Proxy anzeigen oder ändern

## Beispiele

Den von dnf verwendeten Proxy festlegen

```sh
x dnf proxy use http://127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist (höhere Priorität als use)

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | Den von dnf verwendeten Proxy festlegen |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | Den von dnf verwendeten Proxy deaktivieren |
| [x dnf proxy try](#x-dnf-proxy-try) | Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist |
| [x dnf proxy untry](#x-dnf-proxy-untry) | Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist |
| [x dnf proxy run](#x-dnf-proxy-run) | Den Code des Proxys ausführen |


### x dnf proxy use

Den von dnf verwendeten Proxy festlegen


- **Verwendung**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

Den von dnf verwendeten Proxy deaktivieren


- **Verwendung**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x dnf proxy try
```

### x dnf proxy untry

Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x dnf proxy untry
```

### x dnf proxy run

Den Code des Proxys ausführen


- **Verwendung**:

```sh
x dnf proxy run
```