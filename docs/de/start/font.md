---
url: /de/start/font.md
---

# Schriften auf verschiedenen Plattformen installieren

Viele moderne Terminal-Werkzeuge und Lösungen zur Verschönerung der Oberfläche brauchen zusätzliche Schriftpakete, um Symbole, Sonderzeichen oder dekorative Zeichen korrekt darzustellen. Typische Anwendungsfälle sind:

- **Verbesserte Dateilisten-Anzeige**: Werkzeuge wie `lsd` steigern die Lesbarkeit mit Dateityp-Symbolen
- **Verschönerte Terminal-Prompts**: Werkzeuge wie [starship](/de/mod/starship.md), [ohmyposh](/de/mod/ohmyposh.md) und [x theme](/de/mod/theme.md) brauchen Schriften, um Git-Status, kleine Symbole und andere dekorative Informationen anzuzeigen

Diese Werkzeuge verwenden meist gepatchte Schriften aus dem Projekt [Nerd Fonts](https://www.nerdfonts.com/). Nerd Fonts enthalten gepatchte Versionen verbreiteter Schriften (wie FiraCode, Hack, JetBrains Mono usw.), die Powerline-Symbole und Tausende von Icons integrieren.

::::ol
:::li Schriften herunterladen und installieren
Mit dem Modul `x font` findest und lädst du Schriften:

```bash
# fzf-interaktive TUI aktivieren, um Schriften auszuwählen und herunterzuladen
x font i

# Eine bestimmte Schrift direkt herunterladen
x font install nerd/FiraCode
```

> Details zum Modul `x font` findest du in der [speziellen Dokumentation](/de/mod/font/cookbook-1.md).
:::

:::li Terminal-Schrift einrichten
Nachdem du die Schriften ins System installiert hast, musst du den Terminal-Emulator manuell darauf einstellen.

**Windows Terminal**
1. Terminal-Einstellungen öffnen --> "Standard" auswählen --> auf "Darstellung" klicken --> im Feld für die Schriftart deine bevorzugte Schrift wählen --> auf "Speichern" klicken
   ![terminal_font.win](/de/image/start/terminal_font.win.1.webp)
2. Alternativ kannst du die `settings.json` des Terminals öffnen und `font.face` auf den gewünschten Schriftnamen setzen:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

Nach der Einrichtung startest du das Terminal neu, damit die Schrift wirksam wird.

**macOS Terminal**
1. Terminal-Einstellungen öffnen --> "Profil" auswählen --> auf "Ändern" bei der Schrift klicken --> im Feld für die Schrift deine bevorzugte Schrift wählen
   ![terminal_font.darwin](/de/image/start/terminal_font.darwin.1.webp)

Nach der Einrichtung startest du das Terminal neu, damit die Schrift wirksam wird.

Falls die Symbole immer noch nicht korrekt dargestellt werden, prüfe, ob der Schriftname im Terminal richtig gesetzt ist, oder probiere eine andere Nerd-Font-Variante aus.
:::
::::

## FAQ

:::details Wie konfiguriere ich Schriften für andere Terminal-Emulatoren und Code-Editoren? {open}

Für weitere Terminal-Emulatoren und Code-Editoren findest du die Anleitungen in der [speziellen Dokumentation](/de/mod/font/cookbook-2.md).
:::
