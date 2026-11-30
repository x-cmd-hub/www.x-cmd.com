---
url: /de/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## Überblick

fish (Friendly Interactive Shell) ist eine benutzerfreundliche, intelligente Kommandozeilen-Shell. Das x-cmd-Toolkit integriert sich in fish und bringt dir auf deiner Kommandozeilen-Reise mehr Spaß und Effizienz.

## x-cmd installieren

::::ol
:::li Installation mit einem Einzeiler
Installiere mit curl oder wget:

```bash
curl https://get.x-cmd.com | sh
```

oder

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Automatisches Laden beim Start
Konfiguriere fish so, dass x-cmd beim Start automatisch geladen wird:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Wenn der Befehl x in der aktuellen Shell (etwa bash) bereits verfügbar ist, kannst du auch das tun:

```bash
x fish --setup
```
:::
::::

:::info Tipps
- Fish ist nicht installiert? `x fish` lädt für dich die neueste stabile Version herunter und startet sie
- `x fish` bevorzugt das systemweit installierte fish; wenn es nicht gefunden wird, wird es automatisch heruntergeladen
:::

## Theme-Anpassung

Das [Theme-Modul](/de/mod/theme.md) von x-cmd unterstützt nur POSIX-Shells, über x-cmd kannst du aber die Themes von ohmyposh und starship verwenden:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd liefert eigene [starship](/de/mod/starship.md)- und [ohmyposh](/de/mod/ohmyposh.md)-Module mit automatischer Installation, Konfiguration und Theme-Vorschau.

:::info Wichtige Hinweise
- Nach dem Setzen eines Themes lädt fish es beim Start mit x-cmd automatisch, eine manuelle Konfiguration ist nicht nötig
- ohmyposh unterstützt fish-Versionen unter 3.3 nur eingeschränkt. Ein Upgrade auf 3.3 oder höher empfiehlt sich, oder du nimmst stattdessen starship
:::

## Intelligente Vervollständigung

Nach dem Start von x-cmd sind die Vervollständigungsfunktionen von fish automatisch aktiv.

## So funktioniert `x fish --setup`

fish lädt standardmäßig die Datei `$HOME/.config/fish/config.fish`. `x fish --setup` fügt diese Zeile am Anfang ein:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

Zusätzlich initialisiert der Befehl die Datei `$HOME/.x-cmd.root/local/data/fish/rc.fish`. Der Quellcode ist im [x-cmd-Repository](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish) verfügbar.

## `x fish`: Fish-Skripte ausführen

Auch ohne vorinstalliertes fish kannst du `x fish` nutzen, um fish-Skripte herunterzuladen und auszuführen:

```bash
x fish                  # Interaktive fish-Shell

x hi.fish               # hi.fish im aktuellen Verzeichnis ausführen
x fish hi.fish          # Gleichwertiger Befehl

x ljh:hi.fish           # Skript des Autors ljh aus dem x-cmd-Hub ausführen
x fish ljh:hi.fish      # Gleichwertiger Befehl
```

Weitere Informationen zum [x-cmd-Hub-Service](https://hub.x-cmd.com) findest du in der [Dokumentation des hub-Moduls](/de/mod/hub.md).

## x-cmd in Fish-Skripten verwenden

### x-cmd ist bereits installiert

Wenn x-cmd in der Umgebung bereits installiert ist, kannst du `x fish` zum Ausführen von Skripten verwenden:

```fish
# v0.5.10 und neuer werden unterstützt
source $HOME/.x-cmd.root/boot/rc.fish

# Jetzt kannst du x-Befehle im Skript verwenden
```

**Hinweise:**
- Anders als andere Shells lädt fish `config.fish` beim Ausführen von Skripten (nicht-interaktiver Modus) standardmäßig mit
- Mit dem Flag `--no-config` oder `-N` verhinderst du das Laden

### x-cmd bei Bedarf installieren

Installiere x-cmd bei Bedarf in Fish-Skripten (stelle sicher, dass curl oder wget installiert ist):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# v0.5.10 und neuer werden unterstützt
source $HOME/.x-cmd.root/boot/rc.fish
# Jetzt kannst du x-Befehle im Skript verwenden
```

Wenn du Fragen hast, melde dich gerne mit [Feedback](/de/start/community.md) im [x-cmd-Quellrepository](https://github.com/x-cmd/x-cmd).
