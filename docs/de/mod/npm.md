---
url: /de/mod/npm.md
---
# x npm

Node-Paketmanager


::: info Erweitert die Unterbefehle und Optionen von 'npm'.
Die offizielle Website finden Sie unter https://docs.npmjs.com.

Weitere Informationen erhalten Sie mit `x npm help`.
:::


## Verwendung

```sh
x npm [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert den Befehl `npm` und dessen Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | npm-bezogene Informationen mit DuckDuckGo suchen |
| [x npm ddgoai](#x-npm-ddgoai) | Eine Liste von Inhalten zu npm mit DuckDuckGo und dem KI-Modul zusammenfassen |
| [x npm install](#x-npm-install) | npm-Paket und seine Abhängigkeiten installieren |


### x npm ddgo

npm-bezogene Informationen mit DuckDuckGo suchen


- **Beispiele**:

npm-Paket für die Changelog-Erzeugung suchen

```sh
x npm : gen changelong package
```

- **Verwendung**:

```sh
x npm ddgo|: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff |


### x npm ddgoai

Eine Liste von Inhalten zu npm mit DuckDuckGo und dem KI-Modul zusammenfassen


- **Beispiele**:

Liste von Inhalten zum npm-Tool für Git-Hooks mit ddgo- und ai-Modellen zusammenfassen

```sh
x npm :: git hooks tool
```

- **Verwendung**:

```sh
x npm ddgoai|:: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ziel-Schlüsselwort |


### x npm install

npm-Paket und seine Abhängigkeiten installieren


- **Verwendung**:

```sh
x npm install|i [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--nv` | Interaktive Auswahl der npm-Abhängigkeiten aktivieren |
