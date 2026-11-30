---
url: /de/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## Überblick

Nushell ist eine Shell auf Basis von Rust und bietet eine moderne Benutzeroberfläche sowie leistungsfähige Funktionen zur Datenverarbeitung. Das x-cmd-Toolkit integriert sich in Nushell, um dessen Funktionsumfang und Bedienung zu verbessern.

## x-cmd installieren

::::ol
:::li Installation mit einem Einzeiler
Lade x-cmd herunter und installiere es in Nushell mit curl oder wget:

```bash
curl https://get.x-cmd.com | sh
```

oder

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Vorhandene x-cmd-Installation aktivieren
Wenn x-cmd bereits installiert ist, die Befehle in Nushell aber nicht gefunden werden:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## Theme-Anpassung

Das [Theme-Modul](/de/mod/theme.md) von x-cmd unterstützt nur POSIX-Shells, über x-cmd kannst du aber ganz einfach die Themes von ohmyposh und starship verwenden:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd liefert eigene [starship](/de/mod/starship.md)- und [ohmyposh](/de/mod/ohmyposh.md)-Module mit automatischer Installation, Konfiguration und Theme-Vorschau. Mit den einheitlichen Befehlen zur Theme-Steuerung setzt du ganz einfach dein Wunschtheme.

## So funktioniert `x nu --setup`

Beim Ausführen von `x nu --setup` wird eine Startzeile in `$HOME/.config/nushell/env.nu` eingefügt:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

Diese Zeile:
- bindet erweiterte Funktionen ein
- ergänzt PATH-Einträge
- endet mit dem Marker-Kommentar `# boot up x-cmd.`

:::tip Konfigurationsempfehlung
Wenn du Werkzeuge über x-cmd installierst (wie starship oder asdf), die in env.nu aktiviert oder konfiguriert werden müssen, setze deinen Konfigurationscode **hinter** den x-cmd-Aktivierungscode.
:::

## FAQ

:::details Unterstützungsstatus {open}
1. **Unterstützt die Installation mit pixi und die automatische Aktivierung**

2. **Unterstützung für Aliase mit @-Präfix**
   - Aliase mit @-Präfix werden vor allem für LLM-Module verwendet (etwa @gpt, @gemini und @o im chat-Modul sowie @zh und @en im writer-Modul)
   - Da Nushell Aliase mit @-Präfix nicht unterstützt, werden die Aliase des writer-Moduls stattdessen als `a:en` und `a:zh` bereitgestellt
   - Derzeit lassen sich Aliase in Nushell nicht beim Start über `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` abschalten

**Hinweis**: Der obige Support befindet sich derzeit in der Beta-Phase.
:::

:::details Aktuelle Probleme {open}
**Pipe-Problem**: Wenn du x-Befehle in Funktionen einpackst, um auf Nushell-Umgebungsvariablen zuzugreifen, wird die Behandlung und Erkennung von Pipes problematisch. Deshalb schaltet der aktuelle x-Befehl Umgebungsvariablen ab und übergibt die Werte über Dateien, damit Pipes richtig funktionieren.
:::
