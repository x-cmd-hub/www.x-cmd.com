---
url: /de/mod/mirror/dnf.md
---
# x mirror dnf

Einrichtung des dnf-Spiegels für dnf

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | Verfügbare Spiegelquellen auflisten |
| [x mirror dnf current](#x-mirror-dnf-current) | Die URL der aktuellen Spiegelquelle abrufen |
| [x mirror dnf set](#x-mirror-dnf-set) | Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen |
| [x mirror dnf unset](#x-mirror-dnf-unset) | Die Quelle auf das ursprüngliche offizielle zurücksetzen |


### x mirror dnf ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x mirror dnf ls
```

### x mirror dnf current

Die URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x mirror dnf current
```

### x mirror dnf set

Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen


- **Verwendung**:

```sh
x mirror dnf set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x mirror dnf unset

Die Quelle auf das ursprüngliche offizielle zurücksetzen


- **Verwendung**:

```sh
x mirror dnf unset
```