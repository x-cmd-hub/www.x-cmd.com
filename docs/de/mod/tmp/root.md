---
url: /de/mod/tmp/root.md
---
# x tmp root

Verwaltung des temporären Stammverzeichnisses (Standard: get)

## Verwendung

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Unterbefehl (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Pfad (nur für den Unterbefehl set erforderlich) |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Aktuelles temporäres Stammverzeichnis abrufen |
| [x tmp root set](#x-tmp-root-set) | Temporäres Stammverzeichnis setzen |


### x tmp root get

Aktuelles temporäres Stammverzeichnis abrufen


- **Verwendung**:

```sh
x tmp root get
```

### x tmp root set

Temporäres Stammverzeichnis setzen


- **Verwendung**:

```sh
x tmp root set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad des neuen temporären Stammverzeichnisses |
