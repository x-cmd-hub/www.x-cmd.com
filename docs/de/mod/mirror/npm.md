---
url: /de/mod/mirror/npm.md
---
# x mirror npm

Einrichtung des npm-Spiegels für die Javascript/Typescript Entwicklung

## Beispiele

Verfügbare npm-Spiegelquellen auflisten

```sh
x mirror npm ls
```

Die URL der aktuell von npm verwendeten Spiegelquelle abrufen

```sh
x mirror npm current
```

npm so einrichten, dass es die Alibaba-Cloud-Spiegelquelle verwendet

```sh
x mirror npm set npmmirror
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | Verfügbare Spiegelquellen auflisten |
| [x mirror npm set](#x-mirror-npm-set) | Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen |
| [x mirror npm current](#x-mirror-npm-current) | Die URL der aktuellen Spiegelquelle abrufen |
| [x mirror npm unset](#x-mirror-npm-unset) | Die Quelle auf das ursprüngliche offizielle zurücksetzen |


### x mirror npm ls

Verfügbare Spiegelquellen auflisten


- **Verwendung**:

```sh
x mirror npm ls
```

### x mirror npm set

Spiegelquelle festlegen, eine aus den aktuellen Spiegelquellen auswählen und dann einstellen


- **Verwendung**:

```sh
x mirror npm set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Spiegelquelle |


### x mirror npm current

Die URL der aktuellen Spiegelquelle abrufen


- **Verwendung**:

```sh
x mirror npm current
```

### x mirror npm unset

Die Quelle auf das ursprüngliche offizielle zurücksetzen


- **Verwendung**:

```sh
x mirror npm unset
```