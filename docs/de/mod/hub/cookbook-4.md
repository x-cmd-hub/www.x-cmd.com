---
url: /de/mod/hub/cookbook-4.md
---

# x-cmd hub

Lade alles hoch und habe in Sekunden einen direkten Link. Funktioniert über Web, CLI und API und lässt sich mit einem Klick in dein eigenes Cloudflare-Konto deployen.

## Die fehlende Klammer im Entwickler-Workflow

> **Zwischen Gits „permanentem Archiv" und S3s „Massenspeicher" klafft eine übersehene Lücke.**
>
> Quellcode und Container-Images werden in bester Ordnung gehalten, während „flüchtige" Inhalte — Build-Artefakte, Testberichte, Wegwerf-Demos — obdachlos bleiben.
>
> Der Status quo besteht aus Kompromissen: S3-IAM-Policies einzurichten, nur um ein 10KB-Log zu teilen, ist **Over-Engineering**; Build-Outputs nach Git zu committen ist eine **betriebliche Katastrophe**; und sich auf private Cloud-Laufwerke oder IM-Tools zu verlassen ist eine **Sackgasse für die Automatisierung**.
>
> **x-cmd hub füllt diese fehlende Lücke.** Es ist ein sofort verfügbares Verteilungszentrum für Entwickler, das die Verlässlichkeit von Cloud-Speicher mit der Geschwindigkeit einer lokalen CLI verbindet.

## Vier Kernszenarien: von „gut genug" zu „professionell"

::::ul
:::li 01. Auslieferung: professionell bleiben, ohne „Download-Friction"
**Das Problem:** Ein Paket an einen Kunden schicken. E-Mail-Anhänge sind zu groß, und Links zu Drittanbieter-Cloud-Laufwerken begrüßen den Empfänger mit Werbewänden, Cookie-Bannern oder sogar erzwungenem Login.

**Die Lösung:** `x hub put app.zip --public`. Was du dem Kunden gibst, ist ein sauberer Direktlink **auf deiner eigenen Domain** — ohne Beiwerk, Download mit einem Klick. Passwortschutz und automatisches Ablaufdatum sind unterstützt, so bleibt der Auslieferungsprozess wirklich professionell.
:::

:::li 02. Demos: zeigen, nicht nur senden
**Das Problem:** Ein Projekt-ZIP zu schicken heißt, der Empfänger muss durch „herunterladen → entpacken → Einstiegsdatei suchen → lokal ansehen". Jeder zusätzliche Schritt kostet 20 % deiner Wertlieferung.

**Die Lösung:** Lade das ZIP hoch und es wird sofort zu einer laufenden statischen Website. x-cmd hub entpackt es automatisch und erkennt `index.html`. Ein Klick auf den Link und der Empfänger sieht eine funktionierende Seite — der schnellste Weg vom Prototyp zur Demo.
:::

:::li 03. Zusammenarbeit: Markdown wirklich lesbar machen
**Das Problem:** `.md`-Dateien per E-Mail oder Slack zu schicken bedeutet, der Empfänger sieht entweder rohe Markup-Suppe oder muss die Datei herunterladen und in einem eigenen Editor öffnen.

**Die Lösung:** Lade die Notiz hoch und sie rendert sofort als gepflegte Nur-Lese-Seite, mit Mermaid-Diagrammen und umgeschriebenen relativen Links. Geteilt wird ein **navigierbares, interaktives leichtgewichtiges Dokument**, kein Blob aus Rohtext.
:::

:::li 04. Monitoring: Automatisierungsausgaben „beobachtbar" machen
**Das Problem:** Testberichte und HTML-Coverage-Ergebnisse aus CI/CD-Läufen liegen meist auf dem Build-Rechner. Schon ein kurzer Blick bedeutet, herausfinden zu müssen, wie man sie herausfucht.

**Die Lösung:** Setze ein `x hub put` ans Ende des Skripts. Die Berichte werden automatisch mit einem permanenten Link hochgeladen, und die Web-Konsole zeigt die Zugriffe in Echtzeit — ob wirklich jemand hingesehen hat und wie oft — und schließt die Feedback-Schleife für real.
:::
::::

## Zwei Engines: Effizienz und Kontrolle

::::ul
:::li 💻 Die Terminal-Perspektive (die Effizienz)
`x-cmd hub` ist tief in das `x-cmd`-Toolkit integriert und liefert ein schnelles Arbeitsgefühl:

```bash
# Share-Link in Sekunden bekommen
$ x hub share --file <file_path>

# Eine Datei vom Client hochladen
$ x hub put <file_path>

# Eine entfernte Textdatei direkt lesen, ganz ohne Download
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 Die Web-Perspektive (die Steuerungsebene)
Eine intuitive grafische Konsole gibt dir einen globalen Blick auf deine Cloud-Assets:

- **Asset-Dashboard**: alle hochgeladenen Dateien auf einem Bildschirm verwalten, statt URLs aus der Terminal-Historie zu wühlen
- **Content-Vorschau**: gerendertes Markdown online ansehen
- **Traffic-Statistik**: Echtzeit-Einblick in Klicks und Bandbreitenverbrauch je Link
:::
::::

## Roadmap: Auf dem Weg zu einem KI-getriebenen Repository

Es geht nicht nur um Speicher — der Plan ist, KI in jedes Byte des Entwickler-Workflows zu bringen:

- [ ] **KI-Semantiksuche**: Frage in natürlicher Sprache stellen — „finde den Testbericht von letzter Woche zum Payment-Modul" — und die KI findet den Inhalt
- [ ] **KI-Onlinebearbeitung**: Markdown und Code direkt in der Web-Oberfläche polieren, zusammenfassen oder übersetzen
- [ ] **Code-Highlighting-Engine**: native Vorschaunterstützung für alle gängigen Programmiersprachen, nicht nur Markdown

## Deine Daten bleiben in deiner Infrastruktur

Basiert auf Cloudflare Workers + R2 + D1. Deploye direkt in dein eigenes CF-Konto und nutze deine eigene Domain. **Keine Server-Betriebskosten, volle Kontrolle über deine Daten.**

[Jetzt starten](https://hub.x-cmd.com) | [Auf GitHub ansehen](https://github.com/x-cmd-hub/x-hub)
