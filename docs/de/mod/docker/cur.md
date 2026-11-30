---
url: /de/mod/docker/cur.md
---
# x docker cur

Standardwerte für die aktuelle Docker-Sitzung verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Standardwerte für die aktuelle Docker-Sitzung festlegen, die vom Modul verwendet werden |


### x docker cur set

Standardwerte für die aktuelle Docker-Sitzung festlegen, die vom Modul verwendet werden


- **Verwendung**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | China-Spiegelserver bei der Image-Erstellung verwenden (aktivieren oder deaktivieren) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Standard-Image für die snap-basierte Ausführung |


### x docker cur set refitcnmirror=

China-Spiegelserver bei der Image-Erstellung verwenden (aktivieren oder deaktivieren)


- **Verwendung**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Standard-Image für die snap-basierte Ausführung


- **Verwendung**:

```sh
x docker cur|--cur set snapdefault=
```