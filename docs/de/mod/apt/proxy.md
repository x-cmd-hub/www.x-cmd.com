---
url: /de/mod/apt/proxy.md
---
# x apt proxy

Den aktuell für apt verwendeten Proxy anzeigen oder ändern

## Beispiele

Den von apt verwendeten Proxy festlegen

```sh
x apt proxy use http://127.0.0.1:8234
```

Einen temporären Proxy festlegen, der nur für die aktuelle Shell gültig ist

```sh
x apt proxy try http://127.0.0.1:8234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | Den von apt verwendeten Proxy festlegen |
| [x apt proxy unuse](#x-apt-proxy-unuse) | Den von apt verwendeten Proxy deaktivieren |
| [x apt proxy try](#x-apt-proxy-try) | Einen nur für die aktuelle Shell gültigen Proxy festlegen |
| [x apt proxy untry](#x-apt-proxy-untry) | Einen nur für die aktuelle Shell gültigen Proxy deaktivieren |
| [x apt proxy run](#x-apt-proxy-run) | Den Code des Proxys ausführen |


### x apt proxy use

Den von apt verwendeten Proxy festlegen


- **Verwendung**:

```sh
x apt proxy use
```

### x apt proxy unuse

Den von apt verwendeten Proxy deaktivieren


- **Verwendung**:

```sh
x apt proxy unuse
```

### x apt proxy try

Einen nur für die aktuelle Shell gültigen Proxy festlegen


- **Verwendung**:

```sh
x apt proxy try
```

### x apt proxy untry

Einen nur für die aktuelle Shell gültigen Proxy deaktivieren


- **Verwendung**:

```sh
x apt proxy untry
```

### x apt proxy run

Den Code des Proxys ausführen


- **Verwendung**:

```sh
x apt proxy run
```