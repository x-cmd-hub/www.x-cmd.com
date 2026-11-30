---
url: /de/mod/dnf/mirror.md
---
# x dnf mirror

Den dnf-Spiegel für Debian/Ubuntu festlegen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | Die verfügbaren Spiegelquellen auflisten |
| [x dnf mirror current](#x-dnf-mirror-current) | URL der aktuellen Spiegelquelle abrufen |
| [x dnf mirror set](#x-dnf-mirror-set) | Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und übernehmen |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Die Quelle auf die offizielle Originalquelle zurücksetzen |


### x dnf mirror ls

Die verfügbaren Spiegelquellen auflisten


- **Verwendung**:

```sh
x dnf mirror ls
```

### x dnf mirror current

URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x dnf mirror current
```

### x dnf mirror set

Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und übernehmen


- **Verwendung**:

```sh
x dnf mirror set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x dnf mirror unset

Die Quelle auf die offizielle Originalquelle zurücksetzen


- **Verwendung**:

```sh
x dnf mirror unset
```