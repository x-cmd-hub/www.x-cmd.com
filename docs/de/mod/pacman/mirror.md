---
url: /de/mod/pacman/mirror.md
---
# x pacman mirror

Den von pacman aktuell verwendeten Spiegelserver anzeigen oder ändern

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | Die verfügbaren Spiegelquellen auflisten |
| [x pacman mirror current](#x-pacman-mirror-current) | URL der aktuellen Spiegelquelle abrufen |
| [x pacman mirror set](#x-pacman-mirror-set) | Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und dann setzen |
| [x pacman mirror unset](#x-pacman-mirror-unset) | Die Spiegelkonfiguration wiederherstellen |


### x pacman mirror ls

Die verfügbaren Spiegelquellen auflisten


- **Verwendung**:

```sh
x pacman mirror ls
```

### x pacman mirror current

URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x pacman mirror current
```

### x pacman mirror set

Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und dann setzen


- **Verwendung**:

```sh
x pacman mirror set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x pacman mirror unset

Die Spiegelkonfiguration wiederherstellen


- **Verwendung**:

```sh
x pacman mirror unset
```