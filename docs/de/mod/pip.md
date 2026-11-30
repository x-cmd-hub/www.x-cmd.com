---
url: /de/mod/pip.md
---
# x pip

Verbesserter pip-Befehl


::: info Erweitert die Optionen von 'pip'.
Siehe die offizielle Website https://pip.pypa.io/en/stable/.

Weitere Informationen finden Sie unter `x pip help`.
:::


## Verwendung

```sh
x pip [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `pip`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Die interaktive Benutzeroberfläche verwenden, um auszuwählen, welche Apps installiert werden sollen |
| [x pip install](#x-pip-install) | Pakete installieren |
| [x pip audit](#x-pip-audit) | Die Python-Umgebung auf Pakete mit bekannten Sicherheitslücken prüfen |


### x pip --nv

Die interaktive Benutzeroberfläche verwenden, um auszuwählen, welche Apps installiert werden sollen


- **Verwendung**:

```sh
x pip --nv
```

### x pip install

Pakete installieren


- **Verwendung**:

```sh
x pip install <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anwendungsname |


### x pip audit

Die Python-Umgebung auf Pakete mit bekannten Sicherheitslücken prüfen


- **Verwendung**:

```sh
x pip audit
```