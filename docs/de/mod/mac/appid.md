---
url: /de/mod/mac/appid.md
---
# x mac appid

Alle im Verzeichnis /Applications installierten Apps mit ihrer App-ID auflisten

## Beispiele

Die im Verzeichnis /Applications installierten Apps auflisten

```sh
x mac appid ls
```

App-ID von Docker Desktop ermitteln

```sh
x mac appid get Docker.app
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | App-IDs aller Apps auflisten |
| [x mac appid get](#x-mac-appid-get) | App-ID einer bestimmten App abrufen |


### x mac appid ls

App-IDs aller Apps auflisten


- **Verwendung**:

```sh
x mac appid ls
```

### x mac appid get

App-ID einer bestimmten App abrufen


- **Verwendung**:

```sh
x mac appid get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | App-Name |
