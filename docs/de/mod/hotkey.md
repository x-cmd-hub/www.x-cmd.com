---
url: /de/mod/hotkey.md
---
# x hotkey

Tastenkürzel an nützliche Widgets in Bash/Zsh binden



  co (Ctrl+X):          "command not found"-Fehler zur KI-Hilfe senden

  fzf-history (Ctrl+R): Befehlsverlauf mit FZF unscharf durchsuchen

  fzf-file (Ctrl+T):    Interaktive Dateisuche mit FZF

  fzf-cd (Alt+C):       Schneller Verzeichniswechsel mit FZF


::: tip
Unterstützt nur Bash- und Zsh-Umgebungen
:::


## Beispiele

Das co-Widget vorübergehend ausprobieren. Strg+X drücken, um KI-Hilfe zu erhalten

```sh
x hotkey try co
```

Tastenkürzel dauerhaft aktivieren. Strg+R Verlauf, Strg+T Dateien, Alt+C Verzeichnisse

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

fzf-cd aus dem Autostart entfernen. Jetzt noch nutzbar, Alt+C nach Neustart der Shell wirkungslos

```sh
x hotkey unuse fzf-cd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hotkey try](/de/mod/hotkey/try.md) | Tastenkürzel temporär ausprobieren. Nach Neustart der Shell verloren |
| [x hotkey use](/de/mod/hotkey/use.md) | Tastenkürzel dauerhaft aktivieren |
| [x hotkey unuse](/de/mod/hotkey/unuse.md) | Tastenkürzel aus dem Autostart entfernen (aktuelle Sitzung funktioniert weiter, nach Neustart der Shell wirkungslos) |
| [x hotkey co](/de/mod/hotkey/co.md) | Konfiguration des KI-Assistenten-Widgets |
