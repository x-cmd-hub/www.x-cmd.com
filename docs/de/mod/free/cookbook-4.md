---
url: /de/mod/free/cookbook-4.md
---

# macOS-Speicheranalyse-Werkzeugkasten | Komplette Toolchain vom System bis zum Prozess

`x free` liefert dir einen klaren Überblick über den Speicher auf Systemebene, aber x-cmd bietet eine ganze Reihe professioneller Werkzeuge für tiefere und detailliertere Analysen. Dieser Artikel zeigt dir, wie du je nach Bedarf das richtige Werkzeug wählst — von der Systemebene bis zur Prozessebene.

## Positionierung der Werkzeuge

| Werkzeug | Positionierung | Ideal für | Interaktiv |
|----------|----------------|-----------|------------|
| **x free** | Überblick auf Systemebene | Schneller Überblick über den gesamten Speicherstatus | Nein |
| **x btop** | Details zu einzelnen Prozessen | Speicherverbrauch eines bestimmten Prozesses prüfen | Ja |
| **x btm** | Statistiken des Prozessbaums | Zusammengefassten Speicher von Eltern- und Kindprozessen ansehen | Ja |
| **x ps** | Schnelle Abfrage | Speicher von Prozessen per Kommandozeile prüfen | Nein |
| **m mem** | Tiefe Rohebene | Alle Zähler von vm_statistics64 ansehen | Nein |

## x free: erste Wahl für den Überblick auf Systemebene

Bereits ausführlich behandelt, die Merkmale im Überblick:
- Die Zwei-Ebenen-Architektur (Detail + vm_stat) hilft, die Speicherbelegung zu verstehen
- Farbcodierung erkennt auf einen Blick rückgewinnbaren von nicht rückgewinnbarem Speicher
- Ideal als **erster Schritt** der Analyse

```bash
# Schnellcheck
x free

# CSV-Ausgabe für Skripte
x free --csv

# Laufende Überwachung
x free -s 2
```

## x btop: Powerhouse für die Analyse auf Prozessebene

`x btop` ist der umfassendste Ressourcenmonitor und besonders nützlich, um **herauszufinden, welcher konkrete Prozess den Speicher belegt**.

### Schnellstart (prozessorientierte Ansicht)

```bash
x btop -p 1
```

Der Parameter `-p 1` startet direkt in die prozessorientierte Ansicht und zeigt:
- RSS (Resident Set Size) je Prozess
- VMS (Virtual Memory Size) je Prozess
- Echtzeit-Trendiagramme des Speicherverbrauchs

### Kernoperationen

| Kurzbefehl | Funktion | Szenario der Speicheranalyse |
|------------|----------|------------------------------|
| `m` | Nach Speicher sortieren | Speicherfresser schnell finden |
| `/` | Suchfilter | 'chrome' eingeben, um Chrome-Prozesse zu sehen |
| `p` | Nächstes Preset | Layout der Ansicht wechseln |
| `Shift+p` | Vorheriges Preset | Layout der Ansicht wechseln |
| `?` | Hilfebereich | Alle Kurzbefehle ansehen |
| `q` | Beenden | |

### 4 Preset-Ansichten

```bash
x btop -p 0  # Standard: ausgewogene Anzeige aller Ressourcen
x btop -p 1  # Prozessorientiert: größter Bereich für die Prozessliste (empfohlen für die Speicheranalyse)
x btop -p 2  # CPU-orientiert: größter Bereich für die CPU-Diagramme
x btop -p 3  # Netzwerkorientiert: größter Bereich für den Netzwerkverkehr
```

## x btm: zusammengefasste Statistik des Prozessbaums

`x btm` ähnelt `x btop`, bietet aber eine **Prozessbaum-Ansicht**, die sich ideal für die Analyse von **Eltern-Kind-Prozessbeziehungen** eignet.

### Kernfunktion: Tree Mode

Mit `t` schaltest du den Tree Mode um, die Prozesse werden in einer Eltern-Kind-Hierarchie angezeigt:

```
chrome (parent)
├── chrome Helper (GPU)      234 MiB
├── chrome Helper (Renderer) 189 MiB
├── chrome Helper (Renderer) 156 MiB
├── chrome Helper (Plugin)    89 MiB
└── ...
```

**Der Vorteil**: Du siehst den **gesamten Speicherverbrauch** von Chrome inklusive aller Kindprozesse, statt ihn auf einzelne Prozesse verteilt zu sehen.

### Anwendungsfälle

- Den gesamten Speicherverbrauch von Browsern (Chrome/Safari) analysieren
- Den Gesamtverbrauch von IDE (VS Code) und den zugehörigen Plugin-Prozessen analysieren
- Den Speicher von Prozessgruppen in Microservice-Architekturen analysieren

## x ps: schlanke Schnellabfrage

Wenn du keine interaktive Oberfläche starten willst und nur einen **kurzen Blick per Kommandozeile** auf den Speicher der Prozesse werfen willst:

```bash
# Top 10 Prozesse nach Speicher sortiert anzeigen
x ps -m | head -10

# Einen bestimmten Prozess ansehen
x ps -p chrome

# Knappes Format
x ps --no-header -o pid,comm,rss
```

**Merkmale**:
- Startet sofort (keine Initialisierung der Oberfläche)
- Gut geeignet für Aufrufe in Skripten
- Mit `watch` lässt sich leicht überwachen: `watch -n 2 'x ps -m | head -5'`

## m mem: Experte für die Daten auf tiefer Ebene

`m mem` zeigt alle Felder der Struktur **vm_statistics64** an — die rohen Daten auf der untersten Ebene.

```bash
m mem
```

Beispielausgabe:
```
Size Per Page                 :       16384 (       16.000 KB )
Pages free                    :      131234 (        2.001 GB )
Pages active                  :      599703 (        9.145 GB )
Pages inactive                :      595135 (        9.078 GB )
Pages speculative             :         254 (        3.969 MB )
...
```

**Anwendungsfälle**:
- Referenzdaten in Rohform beim Debuggen von Speicherproblemen
- Überprüfung der Berechnungslogik von `x free`
- Präzise Statistiken auf Seitenebene

**Hinweis**: Die Ausgabe sind reine Zahlen, die du selbst interpretieren und berechnen musst.

## Workflow mit Werkzeugkombination

### Szenario 1: Speichermangel entdecken

```bash
# 1. Zuerst den Überblick auf Systemebene prüfen (bestätigen, dass der Speicher wirklich knapp ist)
x free

# 2. Speicherhungrige Prozesse finden
x btop -p 1
# Mit 'm' sortieren, um zu sehen, wer den Speicher belegt

# 3. Bei Multi-Prozess-Apps wie dem Browser btm für den Gesamtverbrauch nutzen
x btm
# Mit 't' in den Tree Mode wechseln
```

### Szenario 2: Skriptautomatisierung

```bash
# Speicherstatus des Systems holen (CSV-Format für Skripte)
x free --csv --no-header

# Prozessspeicher holen (Top 5)
x ps -m | head -5
```

### Szenario 3: Tiefes Debugging

```bash
# Mehrere Datenquellen gleichzeitig ansehen
x free &      # Terminal 1: Überblick
x btop -p 1   # Terminal 2: Prozessdetails
m mem         # Terminal 3: Referenzdaten in Rohform
```

## Auswahlhilfe

| Dein Bedarf | Empfohlenes Werkzeug | Grund |
|--------------|---------------------|-------|
| Schnell prüfen, ob der Speicher reicht | `x free` | Am knappsten, hohe Informationsdichte |
| Herausfinden, welcher Prozess Speicher belegt | `x btop -p 1` | Sortierung nach Speicher ist am intuitivsten |
| Gesamtspeicher von Chrome/VS Code ansehen | `x btm` | Tree Mode mit zusammengefasster Statistik |
| Speicherdaten in Skripten extrahieren | `x free --csv` / `x ps` | Nicht interaktiv, stabiles Ausgabeformat |
| Speicherprobleme debuggen | `m mem` | Rohdaten auf der untersten Ebene |

## Zusammenfassung

x-cmd liefert eine **schichtweise fortschreitende** Werkzeugkette zur Speicheranalyse:

1. **x free** - Beantwortet auf Systemebene die Frage „wo ist der Speicher hin"
2. **x btop/x btm** - Beantwortet auf Prozessebene die Frage „wer belegt den Speicher"
3. **x ps** - Schnelle, schlanke Abfrage
4. **m mem** - Expertenmodus für Rohdaten

Wähle für dein Szenario das passende Werkzeug, um Speicherprobleme effizient zu lokalisieren und zu lösen.
