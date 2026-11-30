---
url: /de/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Überblick

xonsh ist eine Shell auf Basis von Python, die es erlaubt, Python- und Shell-Befehle auf der Kommandozeile zu mischen. Das x-cmd-Toolkit integriert sich in xonsh, um dessen Funktionsumfang und Bedienung zu verbessern.

## x-cmd installieren

::::ol
:::li Mit curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Mit wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Vorhandene x-cmd-Installation aktivieren
Wenn x-cmd bereits installiert ist, die Befehle in xonsh aber nicht gefunden werden:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## Änderungen von `x onsh --setup` an .xonshrc

Beim Ausführen von `x onsh --setup` wird eine Startzeile zu `$HOME/.xonshrc` hinzugefügt, die das Modul [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) aktiviert, wenn xonsh startet.

### Aktivierungscode

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Endet mit dem Marker-Kommentar `# boot up x-cmd.`
- Zweck: erweiterte Funktionen einbinden und PATH-Einträge ergänzen
- Strategie: möglichst wenig Code aus .xonshrc löschen, damit die Konfiguration des Nutzers nicht verloren geht

:::tip Konfigurationsempfehlung
Wenn du Werkzeuge über x-cmd installierst (wie starship oder asdf), die in .xonshrc aktiviert oder konfiguriert werden müssen, setze deinen Konfigurationscode **hinter** den x-cmd-Aktivierungscode.
:::

## FAQ

:::details Unterstützungsstatus {open}
**Unterstützte Systeme/Umgebungen:** Linux, MacOS, WSL, Cygwin, MSYS2 (etwa Gitbash)

**Von x-cmd bereitgestellte Werkzeuge:**
- [Gängige Befehlswrapper](/de/mod/zuz.md): cd, ip, ps, tar, apt, brew usw. -- schlauer als die nativen Befehle
- [Leichtgewichtige Paketverwaltung](/de/pkg/.md): in Shell und awk umgesetzt, um schnell an gängige Software zu kommen
- [Praktische Web-CLI](/de/mod/cht.md): API-Wrapper für github.com, cht.sh usw.
- [KI-Werkzeuge](/de/mod/openai.md): CLI für ChatGPT/Gemini/Jina.ai usw.

**Hinweis**: Der obige Support befindet sich derzeit in der Beta-Phase.
:::

:::details Aktuelle Probleme {open}
1. **Probleme beim Aufruf von @-Befehlen**

   In xonsh wird `@<name>` als Annotation interpretiert. Wenn keine Argumente angegeben werden (etwa `@gemini`), wartet xonsh darauf, dass eine dekorierte Funktion übergeben wird. Du kannst `;` eingeben, um das zu umgehen, etwa `@gemini ;`.

2. **Pipe-Problem**

   Wenn du x-Befehle in Funktionen einpackst, um auf xonsh-Umgebungsvariablen zuzugreifen, wird die Behandlung und Erkennung von Pipes problematisch. Deshalb schaltet der aktuelle x-Befehl Umgebungsvariablen ab und übergibt die Werte über Dateien, damit Pipes richtig funktionieren.
:::
