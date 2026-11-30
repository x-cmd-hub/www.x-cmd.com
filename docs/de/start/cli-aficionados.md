---
url: /de/start/cli-aficionados.md
---

# Über x-cmd

`x-cmd` (gesprochen "x command") ist eine **Kommandozeilen-Toolsammlung und -Bibliothek**, geschrieben in `POSIX shell`, die Nutzern helfen soll, Aufgaben in der Kommandozeile effizienter und angenehmer zu erledigen.

`x-cmd` organisiert den Code intern als [mod (Module)](/de/mod/.md) und ruft extern über `x <mod>`-Befehle verschiedene Funktionsmodule auf, etwa mit [`x ip`](/de/mod/ip.md) die IP-bezogene Funktionalität.

## Hauptmodule

::::ul
:::li Klassische Kommandozeilenwerkzeuge verbessern
Klassische Kommandozeilenwerkzeuge so verpacken, dass sie besser nutzbar sind und lesbarere Ausgaben liefern, etwa [`x ping`](/de/mod/ping.md), [`x cd`](/de/mod/cd.md), [`x apt`](/de/mod/apt.md), [`x git`](/de/mod/git.md)
:::

:::li Paketmanager
Ein [Paketmanager](/de/pkg/get-started.md), der ohne `root`-Rechte auskommt, in `POSIX shell` und `awk` implementiert und Open-Source-Software von Dritten (wie [`node`](/de/pkg/node.md), [`fzf`](/de/pkg/fzf.md), [`nvim`](/de/pkg/nvim.md)) leichtgewichtig und sicher beschafft und nutzt
:::

:::li Leichtgewichtige Skript-CLI
Häufige Kommandozeilenfunktionen integriert und leichter und effizienter bereitgestellt, etwa [`x theme`](/de/mod/theme.md), [`x tldr`](/de/mod/tldr.md), [`x ws`](/de/mod/ws.md), [`x openai`](/de/mod/openai.md)
:::
::::

## Als Kommandozeilen-Toolsammlung

In Kommandozeilen-Interaktionsszenarien ist `x-cmd` die "Infinity Gauntlet" des "Kommandozeilen-Universums", die Module sind die einzelnen "Infinity-Steine":

::::ul
:::li x theme
Verschönert die Kommandozeile, liefert über 130 Prompt-Themes, `symbol`-Funktionen, `emoji`-Funktionen und `transient`-Funktionalität

![x theme](/de/image/start/other-theme.webp)
:::

:::li x advise
Vervollständigt unvollständige Befehle, liefert mit der `Tab`-Taste Vervollständigungsvorschläge und passende Hinweise

![x advise](/de/image/start/other-advise.en.webp)
:::

:::li x install / x pkg
Lädt Software von Dritten herunter und installiert sie, liefert Installationswege für 1000 Softwarewerkzeuge

![x install](/de/image/start/other-install.en.webp)
:::

:::li KI-Module
`x openai` und andere Module können auf `openai` und andere `LLM` zugreifen, etwa um `ChatGPT`-Dienste in der Kommandozeile zu nutzen

![@gpt](/de/image/start/other-gpt.en.webp)
:::
::::

## Als Shell-Bibliothek

`x-cmd` lässt sich als `POSIX shell`-Bibliothek nutzen und liefert wichtige, aber bislang fehlende Funktionen für modernes Skripting:

- Mit den Modulen `x jq` und `x yq` werden `jq` und `yq` automatisch heruntergeladen, um json/yml-Daten aus Web-APIs mit minimaler Umgebungsbelastung zu verarbeiten
- Interaktive Terminal-UI-Komponenten aus dem Modul `x ui` verbessern das Interaktionserlebnis von Skripten bei minimalen Abhängigkeiten

::: warning Vor v1 nicht als Bibliothek empfohlen
- **Im Fokus der aktuellen Entwicklung stehen die Anwendungsmodule**. Es ist geplant, rasch praktische Erfahrung mit Anwendungsmodulen zu sammeln, Anforderungen und die Balance der Designelemente zu klären und die Schnittstellen und das Design von `x-cmd` als Bibliothek stetig zu verfeinern
- **Vor v1 gibt es keine Garantie auf Vorwärtskompatibilität**. Zwar versuchen wir, für bereits als öffentlich dokumentierte Module die Vorwärtskompatibilität zu wahren, aber letztlich werden die Bibliotheksschnittstellen für ein einfaches v1 und gute Nutzererfahrung stetig reduziert und angepasst
- Die besten Aufrufwege für Bibliotheksfunktionen auf den verschiedenen `POSIX shell` werden noch erprobt, mit ausgewogenen Anpassungen auf Basis von Performance, aktueller Mainstream-Hardware, Nutzungsszenarien und anderen Faktoren
:::

## x-cmd und native Befehle

Für klassische Kommandozeilenwerkzeuge und native Befehle (wie `ping`) sind die entsprechenden Module von `x-cmd` kein Ersatz, sondern eine **Erweiterung**, wie Iron Man und Tony:

- Die Module von `x-cmd` konzentrieren sich darauf, die Nutzererfahrung der häufig genutzten Funktionen nativer Befehle (rund 20 %) zu verbessern, ohne die gesamte Funktionalität nativer Befehle zu kapseln (und ohne das zu müssen)
- Systemweit installierte native Befehle setzen in der Regel auf **Stabilität**; die Module von `x-cmd` legen mehr Wert auf bequeme **Interaktion und Nutzererfahrung**
- Für Funktionen, die sich in native Befehle schwer integrieren lassen, nutzt `x-cmd` die Vorteile von `shell`-Skripten, um bei Bedarf Software von Dritten herunterzuladen und deren Funktionsumfang zu erweitern

Am Beispiel des Moduls `x docker`:
- Der Befehl `x docker` kann alle `docker`-Unterbefehle ausführen; die Erweiterungen des Moduls konzentrieren sich vor allem auf Images, Container, Netzwerke und Logs
- `x docker` bietet reichhaltigere Visualisierungen, etwa zeigt `x docker ps` `docker`-Container über eine interaktive APP in der Kommandozeile an und verwaltet sie
- Häufige Befehle haben kürzere Aliase; `x docker` lässt sich etwa zu `xd` abkürzen, `x docker image` zu `xd img`

## Sicherheit und Privatsphäre

::::ul
:::li Transparenter Code
In `shell` und `awk` implementiert, jede Zeile Code kann geprüft und verifiziert werden
:::

:::li Zuverlässige Paketquellen
Die Pakete im pkg-System werden vom `x-cmd`-Team aus offiziellen Quellen bestätigt und neu gepackt, um mögliche Sicherheitsprobleme zu minimieren
:::

:::li Container-Sandbox zuerst
Anwendungen und Dienste werden vorrangig in Sandbox-Umgebungen isoliert, um Risiken zu senken und die Sicherheit zu erhöhen
:::

:::li Sichere Rechteverwaltung
Technologien mit eingebauten Rechteverwaltungsmechanismen wie `Deno` und `WASM` werden bevorzugt, um die Sicherheit der Ausführungsumgebung zu gewährleisten
:::

:::li Minimale Datenweitergabe
Die entwickelten Dienste verwenden und teilen beim Erheben, Übertragen und Verarbeiten von Daten nur die absolut notwendigen Informationen. Bei MAC-Adress-Abfragediensten wird etwa nur die ersten zehn Stellen der MAC-Adresse des Geräts hochgeladen
:::
::::

## Zum Schluss

Das `x-cmd`-Team folgt der `Unix`-Philosophie und will `x-cmd` zu einer sicheren, transparenten, mächtigen und unterhaltsamen Toolsammlung machen.

`x-cmd` begann mit `bash`, nahm mit `shawk` Form an und verbindet sich mit modernen Skript-Ökosystemen, Open-Source-Binärwerkzeugen, Cloud-Diensten und KI/LLM. Auf Basis von `Unix/POSIX`-Umgebungen wird `x-cmd` letztlich zur Infinity Gauntlet für freie Open-Source-Entwickler: kollektive Weisheit in der Hand, Hindernisse für Vorstellungskraft und Kreativität beseitigt und endlose Möglichkeiten eröffnet.

- Schnelle Installation: `eval "$(curl https://get.x-cmd.com)"`
- Ausführlichere Installationsanleitung: [start/install](/de/start/.md)
- Wir freuen uns über einen Stern auf `Github` oder wenn du `x-cmd` Freunden empfiehlst
