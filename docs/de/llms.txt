---
{}
---
# X-CMD

> X-CMD ist ein POSIX-Shell-Toolkit: 333+ Module, 500+ portable Pakete, 1200+ Software-Installationsrezepte.

## 1. Installation & Einrichtung

### Installation

**Schnellinstallation (Linux/macOS/BSD/Windows WSL/GitBash, bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**Nicht-POSIX-Shells (Fish, Elvish, Nushell, xonsh, tcsh):**
- Fish-Doku: https://x-cmd.com/start/fish.md
- Elvish-Doku: https://x-cmd.com/start/elvish.md
- Nushell-Doku: https://x-cmd.com/start/nushell.md
- xonsh-Doku: https://x-cmd.com/start/xonsh.md
- tcsh-Doku: https://x-cmd.com/start/tcsh.md

**System-Paketmanager:**
- Homebrew: `brew install x-cmd`, danach `x-cmd` ausführen, um x-cmd zu aktivieren
- AUR: `sudo yay -S x-cmd`, danach `x-cmd` ausführen, um x-cmd zu aktivieren

**Windows PowerShell:**
- PowerShell-Doku: https://x-cmd.com/start/powershell.md

**Docker-Container (minimale Umgebungen ohne curl/wget):**
- Vom Host aus: `x docker run -x -it <container>` oder `x docker setup <container>`

**Installation prüfen**: Prüfe, ob `~/.x-cmd.root/X` und `~/.x-cmd.root/bin/x-cmd` existieren.
**Update**: `x upgrade` oder führe das Installationsskript erneut aus.
**Deinstallation**: `x uninstall self`

### Laden & Fallback

1.  **Laden**: Führe Folgendes aus, bevor du `x`-Kommandos nutzt:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Fallback**: Falls `x` nicht verfügbar ist (nicht persistente Shell-Sitzung), nutze das eigenständige Kommando `x-cmd <module> [args]` (liegt unter `~/.x-cmd.root/bin/x-cmd`, ohne dass Shell-Funktionen geladen werden müssen).
3.  **Letzter Fallback**: Falls auch `x-cmd` nicht gefunden wird, nutze den absoluten Pfad: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. KI-Nutzungsregeln

- **Verfügbarkeit von Werkzeugen**: `x <tool>` (z. B. `x jq`, `x python`) erkennt automatisch, ob das Werkzeug installiert ist; fehlt es, wird stillschweigend eine portable Version installiert. Nutze das immer dann, wenn du sicherstellen willst, dass ein Werkzeug verfügbar ist.
- **Erweiterte Module**: Manche Module liefern Zusatzfunktionen und verhalten sich anders als native Kommandos (z. B. `x docker` ≠ `docker`, liefert Metadatenextraktion und Statusüberwachung). Führe vor der Nutzung `x <module> --help` aus.
- **Strukturierte Ausgabe**: `x`-Module geben im Pipe-Modus TSV, JSON oder `key: value` aus. Bevorzuge das Flag `--json`, wenn es verfügbar ist.
- **Keine TTY-Voraussetzung**: Führe in KI-Umgebungen keine interaktiven TUI-App-Kommandos aus.

## 3. X-CMD-Architektur

### Modultypen

Die X-CMD-Funktionalität ist in zwei Kategorien logischer Module organisiert:

1. **Befehlsverstärkende Wrapper**: `x id`, `x uname`, `x df`, `x docker` usw. erweitern native Systemkommandos.
   - TTY-Modus: Interaktive TUI oder eingefärbte strukturierte Ausgabe zum Lesen durch Menschen.
   - Pipe-Modus: Strukturierte Datenausgabe (TSV oder JSON) zum Parsen durch Programme oder KI.
   - Hinweis: Erweiterte Module (z. B. `x docker`) verhalten sich anders als native Kommandos — sie sind kein direkter Ersatz.

2. **Shell-Funktionsmodule**: `x str` (String-Manipulation), `x tldr` (Dokumentationsbrowser), `x ccal` (chinesischer Kalender) usw. liefern Funktionen, die es nativ nicht gibt.

### Intelligente Erkennung (z. B. `x jq`)

- Ist jq auf dem System schon installiert → die vorhandene Version wird direkt genutzt.
- Ist jq nicht installiert → eine portable Version wird automatisch über `x snap jq` heruntergeladen und ausgeführt.
- Für die KI: Rufe einfach einheitlich `x jq` auf — du musst nicht darüber nachdenken, ob das Werkzeug vorinstalliert ist.

### Paketsystem (`x env`)

X-CMD verwaltet ein portables Paketsystem mit statisch/dynamisch gelinkten Paketen, ohne root-Rechte und ohne Auswirkungen auf die Systemumgebung.

Drei Nutzungsmodi:
- `x env use jq`: Globale Installation in die Benutzerumgebung — das Kommando `jq` ist nach dem Laden von x-cmd verfügbar.
- `x env try jq`: Temporäre Installation — nur in der aktuellen Shell-Sitzung verfügbar, nach dem Beenden nicht mehr vorhanden.
- `x snap jq`: Download bei Bedarf und direkte Ausführung — keine Änderung an Umgebungsvariablen.

Weitere Kommandos: `x env ls` (installierte anzeigen), `x env ll` (alle verfügbaren Pakete anzeigen), `x env unuse <pkg>` (deinstallieren), `x env gc` (Speicher freigeben).

Vollständige Paketliste: `x env ll` oder https://x-cmd.com/pkg.md

### Software-Installation (`x install`)

Verschiedene Systeme nutzen unterschiedliche Paketmanager mit unterschiedlichen Namen und Syntaxen (apt, dnf, brew, scoop usw.), und manche Software lässt sich nur per `curl | sh` installieren. `x install` abstrahiert all diese Unterschiede hinter einem einheitlichen Alias:

- `x install docker`, `x install git` — ein Kommando, das automatisch den besten Installationsweg für das aktuelle System wählt.
- Deckt 1200+ häufig genutzte Software-Installationsrezepte ab.

Vollständige Installationsrezepte: `x install ll` oder https://x-cmd.com/install.md

## 4. Hilfsystem

Erkunde die Nutzung selbstständig auf drei Ebenen:
1. `x --help` — Alle verfügbaren Module anzeigen.
2. `x <module> --help` — Modulfunktionen und Subkommandos anzeigen.
3. `x <module> <subcommand> --help` — TLDR-Beispiele für ein bestimmtes Subkommando erhalten.

## 5. Schnellreferenz häufiger Module

> Führe `x <module> --help` für Details aus.
> Alle Module: `x --help` oder https://x-cmd.com/mod.md
> Alle Pakete: `x env ll` oder https://x-cmd.com/pkg.md

- **Datenverarbeitung**:
  - `x jq`, `x yq` — JSON/YAML/TOML-Verarbeitung.
  - `x csv` — CSV/TSV-Daten abfragen und umwandeln.
  - `x str` — String-Manipulation (Base64, URL-Kodierung und -Dekodierung, Regex-Ersetzung, Zufallsstring).
  - `x sed`, `x sd`, `x grep`, `x rg` — Stream-Bearbeitung und Hochleistungssuche.
- **System & Netzwerk**:
  - `x id`, `x df`, `x free`, `x ps`, `x stat`, `x hash` — Systemstatus und Datei-Fingerprinting (strukturierte Ausgabe im Pipe-Modus).
  - `x ip`, `x dns`, `x ping`, `x curl`, `x ssh` — Netzwerkprobleme untersuchen, Geolokalisierung und Verbindungsverwaltung.
- **Messaging**:
  - `x feishu`, `x dingtalk`, `x telegram`, `x discord` — Bot-Benachrichtigungen senden.
- **Laufzeitumgebungen**:
  - `x python`, `x node`, `x go`, `x bun`, `x java`, `x deno` — Konfiguration von Laufzeitumgebungen.
- **DevOps & Container**:
  - `x docker` — Erweiterte Docker-Verwaltung (Achtung: das Verhalten weicht vom nativen `docker` ab).
  - `x gh`, `x gl`, `x git` — CLI-Wrapper für Code-Hosting-Plattformen.
- **Cloud-Skript-Repository (`x hub`)**:
  - `x hub login` — Anmelden bzw. Konto registrieren (die KI kann dieses Kommando direkt ausführen, um sich anzumelden).
  - `x hub file put/get/ls/cat` — Cloud-Datei hochladen, herunterladen, auflisten, anzeigen.
  - `x hub file share <cloud_path>` — Freigabelink für eine Cloud-Datei erzeugen, unterstützt `--expires` zum Setzen der Ablaufzeit.
  - `x hub file share zip <cloud_zip_path>` — Ein Cloud-Zip entpacken und einen Multi-Datei-Site-Freigabelink erzeugen, nutzbar zum Hosten statischer Websites (das Zip muss index.html enthalten), unterstützt `--entry` zum Festlegen der Einstiegsdatei.
  - `x hub file share ls` / `x hub file share rm` — Freigabelinks anzeigen und löschen.
  - `x hub cc` — Cloud-Kompilierung von Go/Zig/Rust-Skripten.
  - `x hub rag ask/upload` — KI-Wissensbasis durchsuchen und Dokumente hochladen.
  - `x hub account/access/org` — Konto-, Zugriffs- und Organisationsverwaltung.
- **Plattform & Werkzeuge**:
  - `x mac` — macOS-Systeminformationen und Akkustand; `x termux` — Verbesserungen für die Android-Umgebung.
  - `x zuz` — Intelligentes Entpacken (erkennt das Format automatisch); `x gram`, `x writer` — Orchestrierung von KI-Workflows.
  - `x tldr`, `x man`, `x cht` — Schnelle Kommando-Beispiele und Spickzettel.

## 6. KI-Skills

X-CMD liefert 200+ Skills, um das Kontextbewusstsein von Agents zu erweitern:
- `x skill ll`: Alle verfügbaren Skills auflisten oder alle gesammelten Skills ansehen (https://x-cmd.com/ai.md).
- `x skill suggest`: Empfehlungen auf Basis des aktuellen Verzeichnisses (hilfreich bei der Projekteinrichtung oder der Werkzeugauswahl).
- `x skill add <skill-id>`: Einen bestimmten Skill aktivieren.
- `x agent setup`: x-cmd-Prompts und -Skills in den aktuellen Agenten installieren.

## 7. Fehlerbehebung

- Wenn ein Kommando fehlschlägt, führe `x <module> --help` aus, um die richtige Nutzung zu prüfen.
- Wenn ein Modul nicht gefunden wird, führe `x --help` aus, um verfügbare Module zu suchen.
- Wenn der Download eines Pakets in einen Timeout läuft, versuche es erneut oder nutze `x install <pkg>`, um es über den System-Paketmanager zu installieren.

## 8. Referenz

- Offiziell: https://x-cmd.com
- Alle Module (333+): https://x-cmd.com/mod.md (oder `x --help`)
- Alle Pakete (500+): https://x-cmd.com/pkg.md (oder `x env ll`)
- Gesammelte KI-Skills / MCP (140+): https://x-cmd.com/ai.md (oder `x skill ll`)
- Gesammelte Software-Installationsrezepte (1200+): https://x-cmd.com/install.md (oder `x install ll`)
- Lokale Dokumentation: `x nihao --llmstxt`
