---
url: /de/mod/yum/mirror.md
---
# x yum mirror

Festlegen des yum-Spiegelservers für Debian/Ubuntu

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | Die verfügbaren Spiegelserver auflisten |
| [x yum mirror current](#x-yum-mirror-current) | URL des aktuellen Spiegelservers abrufen |
| [x yum mirror set](#x-yum-mirror-set) | Spiegelserver festlegen, einen aus der aktuellen Liste auswählen und übernehmen |
| [x yum mirror unset](#x-yum-mirror-unset) | Die Quelle auf das originale offizielle zurücksetzen |


### x yum mirror ls

Die verfügbaren Spiegelserver auflisten


- **Verwendung**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

URL des aktuellen Spiegelservers abrufen


- **Verwendung**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Spiegelserver festlegen, einen aus der aktuellen Liste auswählen und übernehmen


- **Verwendung**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Spiegelservers |


### x yum mirror unset

Die Quelle auf das originale offizielle zurücksetzen


- **Verwendung**:

```sh
x yum mirror|--xmirror unset
```