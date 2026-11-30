---
url: /de/mod/apt/mirror.md
---
# x apt mirror

apt-Spiegel für Debian/Ubuntu einstellen

## Beispiele

apt-Spiegelquelle auf den TUNA-Spiegel der Tsinghua-Universität setzen

```sh
x apt mirror set tuna
```

Verfügbare Spiegelquellen auflisten

```sh
x apt mirror ls
```

Spiegelkonfiguration wiederherstellen

```sh
x apt mirror unset
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | Verfügbare Spiegelquellen auflisten |
| [x apt mirror current](#x-apt-mirror-current) | URL der aktuellen Spiegelquelle abrufen |
| [x apt mirror set](#x-apt-mirror-set) | Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und übernehmen |
| [x apt mirror unset](#x-apt-mirror-unset) | Die Spiegelkonfiguration wiederherstellen |


### x apt mirror ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x apt mirror ls
```

### x apt mirror current

URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x apt mirror current
```

### x apt mirror set

Spiegelquelle festlegen: eine aus den aktuellen Spiegelquellen auswählen und übernehmen


- **Verwendung**:

```sh
x apt mirror set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x apt mirror unset

Die Spiegelkonfiguration wiederherstellen


- **Verwendung**:

```sh
x apt mirror unset
```