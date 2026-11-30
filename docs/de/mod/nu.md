---
url: /de/mod/nu.md
---
# x nu

nushell ist eine Rust-basierte Shell, die eine modernere Benutzeroberfläche bietet und leistungsstarke Datenverarbeitungsfunktionen unterstützt.

Dieses Modul bietet hauptsächlich Unterstützung für den Aufruf des x-cmd-Toolkits in nushell; und fügt Funktionen hinzu wie die Suche auf der offiziellen Website ( nushell.sh ) , die Nutzung ohne Installation und das Generieren von nushell-Befehlen mit LLM.

## Beispiele

Ändere die Datei 'env.nu', um das x-cmd-Toolkit (einschließlich x-Befehl, c-Befehl, @gpt, Komma-Befehl usw.) in die nushell-Umgebung einzuführen.

```sh
x nu --setup
```

Durchsuche die nushell.sh-Website nach Inhalten zu "alias" und zeige die Suchergebnisse in einer interaktiven Tabellenansicht an.

```sh
x nu : alias
```

Starte nushell. Wenn nushell nicht bereits lokal installiert ist, wird es automatisch über das x-cmd-pkg-System installiert und verwendet (dieser Vorgang beeinflusst weder Ihre Umgebungsvariablen noch Ihre Abhängigkeiten).

```sh
x nu
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | x-cmd in die nushell-Umgebung injizieren |
| [x nu ddgo](#x-nu-ddgo) | Verwende DuckDuckGo, um auf der nushell-Website nach relevanten Informationen zu suchen |


### x nu setup

x-cmd in die nushell-Umgebung injizieren


- **Verwendung**:

```sh
x nu setup|--setup
```

### x nu ddgo

Verwende DuckDuckGo, um auf der nushell-Website nach relevanten Informationen zu suchen


- **Verwendung**:

```sh
x nu ddgo|: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt |
