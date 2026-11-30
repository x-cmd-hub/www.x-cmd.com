---
url: /de/mod/nanorc.md
---
# x nanorc

Ein-Klick-Einrichtung für die Syntaxhervorhebung von nano (126 Dateitypen) und empfohlene Einstellungen. Schnell aktivieren, aktualisieren oder entfernen


::: tip Befehlsaliase für schnelle Eingabe:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Beispiele

Nano-Editor mit Syntaxhervorhebung einrichten

```sh
x nanorc setup
```

Nano-Konfiguration entfernen

```sh
x nanorc tdown
```

Installierte Syntaxdateien auflisten

```sh
x nanorc ls
```

Syntaxdateien auf die neueste Version aktualisieren

```sh
x nanorc update
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | Nano-Syntaxhervorhebung und Konfiguration einrichten |
| [x nanorc tdown](#x-nanorc-tdown) | Nano-Konfiguration und Syntaxhervorhebungsdateien entfernen |
| [x nanorc update](#x-nanorc-update) | Nano-Syntaxhervorhebungsdateien auf die neueste Version aktualisieren |
| [x nanorc ls](#x-nanorc-ls) | Installierte Nano-Syntaxhervorhebungsdateien auflisten |
| [x nanorc status](#x-nanorc-status) | Nano-Konfigurationsstatus und Inhalt anzeigen |


### x nanorc setup

Nano-Syntaxhervorhebung und Konfiguration einrichten


- **Beispiele**:

Nano-Syntaxhervorhebungsdateien herunterladen und konfigurieren

```sh
x nanorc setup
```

- **Verwendung**:

```sh
x nanorc setup
```

### x nanorc tdown

Nano-Konfiguration und Syntaxhervorhebungsdateien entfernen


- **Beispiele**:

Alle von setup installierten nano-Konfigurationsdateien aufräumen

```sh
x nanorc tdown
```

- **Verwendung**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

Nano-Syntaxhervorhebungsdateien auf die neueste Version aktualisieren


- **Beispiele**:

Neueste Syntaxhervorhebungsdateien herunterladen

```sh
x nanorc update
```

- **Verwendung**:

```sh
x nanorc update
```

### x nanorc ls

Installierte Nano-Syntaxhervorhebungsdateien auflisten


- **Beispiele**:

Alle installierten nanorc-Dateien anzeigen

```sh
x nanorc ls
```

- **Verwendung**:

```sh
x nanorc ls
```

### x nanorc status

Nano-Konfigurationsstatus und Inhalt anzeigen


- **Beispiele**:

~/.nanorc-Status anzeigen und ob der x-cmd-Stil aktiviert ist

```sh
x nanorc status
```

- **Verwendung**:

```sh
x nanorc status
```