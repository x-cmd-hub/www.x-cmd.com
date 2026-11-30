---
url: /de/mod/mirror/apt.md
---
# x mirror apt

Einrichtung des apt-Spiegels für debian/ubuntu

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | Verfügbare Spiegelquellen auflisten |
| [x mirror apt current](#x-mirror-apt-current) | Die URL der aktuellen Spiegelquelle abrufen |
| [x mirror apt set](#x-mirror-apt-set) | Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen |
| [x mirror apt unset](#x-mirror-apt-unset) | Die Spiegelkonfiguration wird wiederhergestellt |


### x mirror apt ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x mirror apt ls
```

### x mirror apt current

Die URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x mirror apt current
```

### x mirror apt set

Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen


- **Verwendung**:

```sh
x mirror apt set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x mirror apt unset

Die Spiegelkonfiguration wird wiederhergestellt


- **Verwendung**:

```sh
x mirror apt unset
```