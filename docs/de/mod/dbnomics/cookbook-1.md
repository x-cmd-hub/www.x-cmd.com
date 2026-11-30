---
url: /de/mod/dbnomics/cookbook-1.md
---

# OpenClaw scheitert an Wirtschaftsdaten? x dbnomics löst das

Du bittest OpenClaw, die US-Inflation zu analysieren. Es feuert eine lange Antwort zurück - scharfes Denken, fehlerfreie Logik -, aber sobald konkrete Zahlen anstehen, fängt es an, auszuweichen.

Nicht, dass es an Fähigkeiten mangelte. Du verlangst von ihm etwas, das ihm grundsätzlich schwerfällt: Daten jagen, die über das Internet verstreut sind. Wirtschaftsdaten liegen auf fast hundert Plattformen: CPI gehört zu BLS, das BIP-Wachstum steckt beim IMF, Wechselkurse verstecken sich beim BIS. Jede Quelle hat ihr eigenes Format, ihre eigenen Definitionen, ihren eigenen Veröffentlichungstakt. Klar, OpenClaw könnte Skripte schreiben, um sie zu crawlen - aber denk mal nach: Würdest du einen Top-Analysten damit beauftragen, den Großteil seiner Zeit mit Copy-Paste zu verbringen?

x dbnomics nimmt dir diesen Schritt komplett ab. 96 Datenplattformen, ein Zugang. Du sagst einfach "Vergleiche die BIP-Wachstumsraten von USA, China, Japan und Deutschland in den vergangenen zehn Jahren." Mach dir keine Gedanken darüber, welche Website die Daten hostet oder wie jedes Feld heißt - alles wird in Sekunden abgerufen und auf eine einzige Zeitachse ausgerichtet. Den Rest übernimmt OpenClaw.

![dbnomics1](/de/image/mod/dbnomics.1_1.webp)
![dbnomics2](/de/image/mod/dbnomics.1_2.webp)

## Schnellstart

Öffne OpenClaw und schicke ihm diese Nachricht. Einmal gesendet, merkt er sie sich für immer:

```bash
Merke: Wann immer du Wirtschaftsdaten abrufen, vergleichen oder analysieren musst, hole sie mit x dbnomics.
```

Dann chatte ganz normal weiter:

```bash
Vergleiche die BIP-Wachstumsraten von USA, China, Japan und Deutschland in den vergangenen zehn Jahren
```

## FAQ

### Q: Was ist x dbnomics?

x dbnomics ist ein Modul im x-cmd-Ökosystem, das die DBnomics-Plattform für Wirtschaftsdaten (v22 API) als CLI kapselt - mit einem eingebauten, leicht zu merkenden Alias-System, das für Menschen wie für KI-Agenten gedacht ist. Es ist in Shell-Skript geschrieben, leichtgewichtig und ohne zusätzliche Laufzeitabhängigkeiten.

### Q: Ist das kostenpflichtig? Muss ich mich registrieren?

Vollständig kostenlos, keine Registrierung nötig, kein API-Key. Die DBnomics-Plattform selbst ist ein offenes Datenaggregationsprojekt. x dbnomics liefert lediglich eine benutzerfreundlichere Kommandozeile und eine Alias-Zuordnung obendrauf. Alle API-Anfragen werden über `x ccmd` eine Stunde lang zwischengespeichert, um zu viele entfernte Anfragen zu vermeiden.

### Q: Welche KI-Agenten werden unterstützt?

Jeder KI-Agent, der Shell-Befehle ausführen kann, wird unterstützt - Claude Code, OpenClaw, Cursor, Copilot, CodeBuddy und mehr. Die Agenten müssen einfach `x dbnomics data <alias>` oder `x dbnomics align <id1> <id2>` aufrufen, sobald sie Wirtschaftsdaten brauchen. Für OpenClaw-Nutzer reicht der einzeilige Prompt aus diesem Artikel für die Konfiguration.

### Q: Welche Datenquellen gibt es?

96 Datenanbieter sind abgedeckt, darunter IMF (World Economic Outlook WEO), BIS (Wechselkurse und Zinssätze des Bank für Internationalen Zahlungsausgleich), ECB (Europäische Zentralbank), World Bank (World Development Indicators und Rohstoffpreise), Eurostat, OECD, UNCTAD, BLS (CPI und Beschäftigung des US Bureau of Labor Statistics), FED (Zinssätze des Federal Reserve H.15) und mehr. Insgesamt rund 43.000 Datensätze.

### Q: Wie unterscheidet sich das vom direkten Besuch der BLS-/IMF-Websites?

Drei zentrale Unterschiede: (1) Du musst dir für jede Plattform weder URLs noch ID-Formate merken - ein Alias genügt; (2) Daten über Plattform- und Frequenzgrenzen hinweg werden automatisch auf einer einheitlichen Zeitachse ausgerichtet - kein manuelles VLOOKUP nötig; (3) drei Ausgabeformate (CSV/TSV/JSON), die sich direkt an awk/Python/R pipen lassen oder in einem KI-Dialog sofort ausgewertet werden können.

### Q: Wie installiere ich es?

`x dbnomics` ist ein Modul von x-cmd. Führe `x dbnomics --help` aus, um die vollständige Dokumentation zu sehen.

### Q: Sind die Daten in Echtzeit?

Die Daten kommen von der DBnomics-Aggregationsplattform. Die Aktualisierungsrate hängt von den jeweiligen Originalquellen ab - monatliche Indikatoren (wie CPI) werden üblicherweise 1–2 Tage nach der Veröffentlichung aktualisiert, jährliche Indikatoren (wie BIP) im Rhythmus ihres Veröffentlichungszyklus. Die DBnomics-Plattform selbst produziert keine Daten; sie aggregiert und standardisiert sie nur. Um das letzte Aktualisierungsdatum eines Indikators zu prüfen, nutze `x dbnomics lastupdate`.
