---
url: /de/mod/pacman/proxy.md
---
# x pacman proxy

Den von pacman aktuell verwendeten Proxy anzeigen oder ändern

## Beispiele

Den für pacman verwendeten Proxy festlegen

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | Den für pacman verwendeten Proxy festlegen |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | Den für pacman verwendeten Proxy deaktivieren |
| [x pacman proxy try](#x-pacman-proxy-try) | Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist |
| [x pacman proxy untry](#x-pacman-proxy-untry) | Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist |
| [x pacman proxy run](#x-pacman-proxy-run) | Den Code des Proxys ausführen |


### x pacman proxy use

Den für pacman verwendeten Proxy festlegen


- **Verwendung**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

Den für pacman verwendeten Proxy deaktivieren


- **Verwendung**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

Einen Proxy festlegen, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

Einen Proxy deaktivieren, der nur für die aktuelle Shell gültig ist


- **Verwendung**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

Den Code des Proxys ausführen


- **Verwendung**:

```sh
x pacman proxy|--xproxy run
```