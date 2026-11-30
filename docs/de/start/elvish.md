---
url: /de/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Überblick

Elvish ist eine moderne Shell, die in Go geschrieben ist und sich für alle eignet, die komplexe Datenverarbeitung und interaktive Operationen auf der Kommandozeile durchführen wollen. Das x-cmd-Toolkit integriert sich in Elvish, um dessen Funktionsumfang und Bedienung zu verbessern.

## x-cmd installieren

::::ol
:::li Mit curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Mit wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Vorhandene x-cmd-Installation aktivieren
Wenn x-cmd bereits installiert ist, die Befehle in Elvish aber nicht gefunden werden:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Mögliche Installationsfehler
Bei der Installation kannst du diese Fehlermeldung sehen:

```sh
sh: Cannot set tty process group (No such process)
```

Das passiert, wenn `sh -i` mit Befehlen aus einer Pipe verwendet wird, weil `sh -i` kein steuerndes Terminal (tty) für die Interaktion bekommen kann. Das ist normales Shell-Verhalten und beeinträchtigt weder die Installation noch den Betrieb von x-cmd. Es kann bedenkenlos ignoriert werden.
:::

## Änderungen von `x elv --setup` an rc.elv

Beim Ausführen von `x elv --setup` werden die folgenden Schritte durchgeführt:

1. Die beiden Module [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) und [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) werden zu `$HOME/.config/elvish/lib` hinzugefügt
2. In `$HOME/.config/elvish/rc.elv` wird eine Zeile ergänzt, die diese Module beim Start aktiviert

### Aktivierungscode

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- Der Code wird vom [elv-Modul-Code](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57) eingefügt
- Endet mit dem Marker-Kommentar `# boot up x-cmd in Elvish.`
- Zweck: erweiterte Funktionen einbinden und PATH-Einträge ergänzen
- Strategie: möglichst wenig Code aus rc.elv löschen, damit Benutzerkonfigurationen nicht versehentlich entfernt werden

:::tip Konfigurationsempfehlung
Wenn du Werkzeuge über x-cmd installierst (wie starship oder asdf), die in `rc.elv` konfiguriert werden müssen, setze deinen Konfigurationscode **hinter** den x-cmd-Aktivierungscode.
:::

## FAQ

:::details Unterstützungsstatus {open}
1. **Unterstützt die Installation mit pixi und die automatische Aktivierung**

2. **Unterstützung für Aliase mit @-Präfix**
   - Aliase mit @-Präfix werden vor allem für LLM-Module verwendet (etwa @gpt und @gemini im chat-Modul sowie @zh und @en im writer-Modul)
   - Da Elvish Aliase mit @-Präfix nicht unterstützt, werden die Aliase des writer-Moduls stattdessen als `a:en` und `a:zh` bereitgestellt
   - Da der `a:`-Ansatz bereits für das Umwickeln von Modulen genutzt wird, aktiviert writer direkt alle Sprach-Aliase (andere Shells aktivieren je nach Systemsprache)
   - Derzeit lassen sich Aliase in Elvish nicht beim Start über `x boot alias disable [chat|writer]` abschalten

**Hinweis**: Der obige Support befindet sich derzeit in der Beta-Phase.
:::
