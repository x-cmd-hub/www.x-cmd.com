---
url: /de/mod/mirror/yum.md
---
# x mirror yum

Einrichtung des yum-Spiegels für centos/redhat

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | Verfügbare Spiegelquellen auflisten |
| [x mirror yum current](#x-mirror-yum-current) | Die URL der aktuellen Spiegelquelle abrufen |
| [x mirror yum set](#x-mirror-yum-set) | Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen |
| [x mirror yum unset](#x-mirror-yum-unset) | Die Quelle auf das ursprüngliche offizielle zurücksetzen |


### x mirror yum ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x mirror yum ls
```

### x mirror yum current

Die URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x mirror yum current
```

### x mirror yum set

Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen


- **Verwendung**:

```sh
x mirror yum set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x mirror yum unset

Die Quelle auf das ursprüngliche offizielle zurücksetzen


- **Verwendung**:

```sh
x mirror yum unset
```