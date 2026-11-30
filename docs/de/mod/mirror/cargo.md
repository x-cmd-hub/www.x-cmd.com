---
url: /de/mod/mirror/cargo.md
---
# x mirror cargo

Einrichtung des cargo-Spiegels für die Rust Entwicklung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | Verfügbare Spiegelquellen auflisten |
| [x mirror cargo current](#x-mirror-cargo-current) | Die URL der aktuellen Spiegelquelle abrufen |
| [x mirror cargo set](#x-mirror-cargo-set) | Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Die Quelle auf das ursprüngliche offizielle zurücksetzen |


### x mirror cargo ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Die URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x mirror cargo current
```

### x mirror cargo set

Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen


- **Verwendung**:

```sh
x mirror cargo set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x mirror cargo unset

Die Quelle auf das ursprüngliche offizielle zurücksetzen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | Verfügbare Rückroll-Quellen auflisten |


### x mirror cargo unset ls

Verfügbare Rückroll-Quellen auflisten


- **Verwendung**:

```sh
x mirror cargo unset ls
```