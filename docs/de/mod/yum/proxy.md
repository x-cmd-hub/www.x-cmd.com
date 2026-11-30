---
url: /de/mod/yum/proxy.md
---
# x yum proxy

Anzeigen oder Ändern des aktuell für yum verwendeten Proxys

## Beispiele

Den für yum verwendeten Proxy festlegen

```sh
x yum proxy use http://127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist

```sh
x yum proxy try http://127.0.0.1:8234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | Den für yum verwendeten Proxy festlegen |
| [x yum proxy unuse](#x-yum-proxy-unuse) | Den für yum verwendeten Proxy entfernen |
| [x yum proxy try](#x-yum-proxy-try) | Einen nur für die aktuelle Shell gültigen Proxy festlegen |
| [x yum proxy untry](#x-yum-proxy-untry) | Einen nur für die aktuelle Shell gültigen Proxy entfernen |
| [x yum proxy run](#x-yum-proxy-run) | Den Code des Proxys ausführen |


### x yum proxy use

Den für yum verwendeten Proxy festlegen


- **Verwendung**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

Den für yum verwendeten Proxy entfernen


- **Verwendung**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

Einen nur für die aktuelle Shell gültigen Proxy festlegen


- **Verwendung**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

Einen nur für die aktuelle Shell gültigen Proxy entfernen


- **Verwendung**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

Den Code des Proxys ausführen


- **Verwendung**:

```sh
x yum proxy|--xproxy run
```