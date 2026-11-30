---
url: /de/mod/free/cookbook-2.md
---

# macOS-Speichermodell im Detail | Design-Philosophie von x free

## Warum ist macOS-Speicher so komplex?

Wenn du einmal den Linux-Befehl `free` benutzt und danach `vm_stat` unter macOS angesehen hast, wirst du dich fragen: Warum sind die Speicherstatistiken von macOS so unübersichtlich? `wired`, `active`, `inactive`, `speculative`, `throttled`, `purgeable`, `occupied`... diese Begriffe überfordern.

**Die Ursache liegt darin, dass macOS komplexe Mechanismen für Speicherkomprimierung und abgestufte Caches verwendet.**

Linux setzt auf ein einfaches Swap-Konzept (Auslagerung auf die Festplatte). macOS hat dagegen den Memory Compressor eingeführt, um Performance und SSD-Lebensdauer gegeneinander abzuwägen — inaktive Speicherseiten werden komprimiert und im Arbeitsspeicher gehalten, statt direkt auf die Platte geschrieben zu werden.

## Kernerkenntnis: das Identitätsmodell von x-cmd

**Zuerst ein Hinweis: Das ist kein Modell aus der offiziellen macOS-Dokumentation — es ist ein vom x-cmd-Team selbst entwickeltes Verständnisrahmenwerk für Speicher.**

Angesichts der komplexen macOS-Speicherstatistik haben wir eine **einfache Identität** formuliert:

```
app + purgeable + cache = active + inactive + spec
```

Die tiefere Bedeutung dieser Gleichung:
- **Detail-Ebene (links)**: Speicher nach **Verwendung** verstehen — Anwendungsdaten, löschbarer Cache, Datei-Cache
- **vm_stat-Ebene (rechts)**: Speicher nach **Zustand** verstehen — aktive Seiten, inaktive Seiten, spekulative Seiten

**Warum ist diese Identität wichtig?**

Sie stellt eine **mathematische Abbildung** zwischen den beiden Sichtweisen her. Auf der Detail-Ebene kannst du verstehen, „wofür mein Speicher genutzt wird" (Anwendung, Cache, rückgewinnbar), und zugleich wissen, welchen physischen Zuständen der vm_stat-Ebene das entspricht.

**Der Wert dieses Modells**:
- **Vermeidet Informationsüberflutung**: Reduziert die über zehn Felder von vm_stat auf 6 Konzepte
- **Behält die Kernerkenntnis**: Welcher Speicher Nutzerdaten sind, welcher rückgewinnbar, welcher vom System reserviert ist
- **Überprüfbarkeit**: Trotz 1–2 % statistischem Fehler gilt die Identität im Kern und zeigt, dass das Modell belastbar ist

## Detail-Ebene und vm_stat-Ebene: zwei Darstellungen des Speichers

Der Kern des Designs von `x free` ist die **Zwei-Ebenen-Sicht**:

```
Detail layer (conceptual view): wired  compressed  app  purgeable  cache  available
                                      ↓         ↓      ↓        ↓       ↓         ↓
vm_stat layer (raw counters): wired   occupied    -        -       -   spec+throt+free
```

### Detail-Ebene: konzeptionelle Sicht für Anwender

Diese Ebene beantwortet die Frage **„wofür wird Speicher verwendet"**:

| Feld | Bedeutung | UI-Metapher |
|-------|-----------|-------------|
| **wired** | Vom Kernel reservierter Speicher (Pages wired down) | 🔴 **Rot** - Vollständig gesperrt, nicht rückgewinnbar |
| **compressed** | Komprimierte Daten | 🔴 **Rot** - Belegt, durch Komprimierung aber weiterhin gesperrt |
| **app** | Arbeitssatz der Anwendung | 🔴 **Rot** - Aktiv genutzter App-Speicher |
| **purgeable** | Löschbarer Cache | 🟢 **Grün** + **Unterstreichung** - Markierung für rückgewinnbaren Speicher |
| **cache** | Datei-Cache | 🟢 **Grün** + **Unterstreichung** - Markierung für rückgewinnbaren Speicher |
| **available** | Sofort verfügbar | 🟢 **Grün** - Echtes „frei" |

**Bedeutung der Farbcodierung:**
- 🔴 **Rot = aktuell belegt**: Speicher, der gerade vom System oder von Anwendungen genutzt wird
- 🟢 **Grün = frei oder voraussichtlich rückgewinnbar**: `purgeable`, `cache`, `available` sowie `free/spec/throt` der vm_stat-Ebene
- **Unterstreichung = Summenbeziehung**: `purgeable + cache + app = active + inactive`

**Hinweis zur Farbe von `app`:**
Theoretisch lässt sich ein Teil des App-Speichers (inactive) komprimieren oder auslagern, wir können aber nicht sauber zwischen aktivem und inaktivem App-Speicher unterscheiden (Schätzfehler könnten sonst zu einer Abweichung vom Gesamtwert führen). Um konservativ zu bleiben, ist `app` rot markiert und **zählt nicht zu `reusable`**. Nur die eindeutig rückgewinnbaren Bereiche `purgeable` und `cache` zählen als wiederverwendbar.

### vm_stat-Ebene: Sicht auf die Rohzähler

Diese Ebene zeigt die **Rohzähler aus dem Befehl `vm_stat`**:

| Feld | Zugehörige Pages | Beschreibung |
|-------|------------------|-------------|
| **wired** | Pages wired down | Identisch zur Detail-Ebene |
| **compressed** | Pages occupied by compressor | Physische Seiten, die der Compressor belegt |
| **active** | Pages active | Zuletzt aktive anonyme Seiten |
| **inactive** | Pages inactive | Inaktive, aber nicht komprimierte Seiten |
| **free** | Pages free | Vollständig frei |
| **spec** | Pages speculative | Vorab reservierte Seiten |
| **throt** | Pages throttled | Gedrosselte Seiten (Limits für Hintergrund-Apps) |

### Detail-Ebene: Übersicht der Felder

| Feld | Berechnung | Beschreibung |
|-------|------------|--------------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **Vom Hardware reservierter Speicher**. Dauerhaft von Firmware, GPU, EFI usw. belegt; das Betriebssystem kann ihn weder verwalten noch nutzen. Auf Macs mit 128 GiB sind normalerweise etwa 1,8–1,9 GiB reserviert |
| **wired** | `Pages wired down` | **Vom Kernel reservierter Speicher**. Umfasst Kernel-Code, Treiber, kritische Datenstrukturen und über `mlock()` gesperrten Speicher. **Kann weder ausgelagert noch komprimiert werden**. Unter Speicherdruck ist dies der einzige vollständig nicht rückgewinnbare Bereich |
| **compressed** | `Pages occupied by compressor` | **Größe der komprimierten Daten**. Physische Seiten, die vom Speicher-Compressor belegt sind. Trotz Komprimierung weiterhin belegt und nicht für andere Zwecke nutzbar |
| **app** | `Anonymous pages - Pages purgeable` | **Arbeitssatz der Anwendung**. Vom Anonym-Speicher tatsächlich genutzter Speicher (ohne löschbaren Anteil). Rot markiert, weil der rückgewinnbare Anteil nicht genau unterschieden werden kann |
| **purgeable** | `Pages purgeable` | **Löschbarer Cache**. Von Anwendungen als löschbar markierter Speicher, der unter Druck gelöscht oder ausgelagert werden kann. Zählt zum rückgewinnbaren Speicher |
| **cache** | `File-backed pages` | **Datei-Cache**. Aus Dateien eingeblendete Speicherseiten, die rückgewonnen werden können. Zählt zum rückgewinnbaren Speicher |
| **available** | `Pages free + Pages throttled` | **Sofort verfügbar**. Echter freier Speicher (ohne spekulative Seiten). Speicher, den das System sofort für neue Anfragen belegen kann |

**Warum haben `purgeable`/`cache` der Detail-Ebene keine direkte Entsprechung in der vm_stat-Ebene?**

Weil sie in `active/inactive` verstreut liegen — macOS' löschbarer Speicher ist eine **Markierung**, kein eigener Seitentyp. `vm_stat` sieht physische Seitenzustände, `purgeable` ist dagegen ein logisches Attribut.

## Identitäten: mathematische Formulierung der Datenkonsistenz

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (Summe der Detail-Ebene = Summe der vm_stat-Ebene)
```

Die letzte Zeile ist die tiefere Bedeutung der Unterstreichungen in `x free`: **eine Abbildung zwischen Detail-Ebene und vm_stat-Ebene durch visuelle Ausrichtung und mathematische Identität**.

## Design-Philosophie: warum diese Konzepte?

### 1. Positionierung: die mittlere Ebene

`x free` ist positioniert als: **professioneller als die GUI (Activity Monitor), einfacher als vm_stat**.

| Werkzeug | Eigenschaften | Problem |
|----------|---------------|---------|
| Activity Monitor | Zu stark vereinfacht (nur App/Wired/Compressed/Used) | Zu wenig Information, die Speicherbelegung bleibt unverständlich |
| vm_stat | Zu tief (rohe Seitenzahlen) | Schwer verständlich, abstrakte Konzepte |
| **x free** | Mittlere Ebene — professionell und doch verständlich | ✅ Ausgewogen zwischen Professionalität und Lesbarkeit |

### 2. Benennung orientiert sich an vm_stat

Namensprinzip: **vm_stat-Terminologie direkt verwenden, keine unnötigen neuen Konzepte einführen**.

| x free Feld | Quelle | Warum keine neuen Begriffe? |
|-------------|--------|-----------------------------|
| `wired` | `Pages wired down` | Direkt übernommen, du kannst mit vm_stat abgleichen |
| `compressed` | `Pages occupied by compressor` | Direkt übernommen, klar und eindeutig |
| `free` | `Pages free` | Direkt übernommen, konsistent zum System |
| `spec` | `Pages speculative` | Abkürzung, aber wiederzuerkennen |

**Bewusst vermiedene Begriffe**:
- Keine Linux-Konzepte wie `buff/cache` oder `shared` (vermeidet Verwirrung zwischen Plattformen)
- Kein neues Begriffssystem losgelöst von vm_stat (die Vergleichbarkeit bleibt erhalten)

### 3. Die Detail-Ebene führt wenige intuitive Konzepte ein

Auf Basis von vm_stat werden nur 3 neue Konzepte eingeführt:

| Neues Konzept | Bedeutung | Grund für die Einführung |
|---------------|-----------|---------------------------|
| **reusable** | Rückgewinnbarer Speicher (purgeable + cache + available) | Vermeidet Verwechslung mit `free` in vm_stat und `available` in der Detail-Ebene |
| **app** | Arbeitssatz der Anwendung (Anonymous - purgeable) | Verständlicher als `anonymous`, vermeidet das Linux-Konzept `anon` |
| **cache** | Datei-Cache (File-backed pages) | Intuitiv, ähnlich zu Linux, aber anders umgesetzt |

**Warum nicht mehr Konzepte?**
- Jedes neue Konzept erhöht die kognitive Last
- Ziel ist ein Gleichgewicht zwischen „vollständigem Verständnis" und „einfachem Verständnis"

### 4. Wert der Identitäten (ungefähr Gleichheiten)

**Frage**: Warum ist eine Abweichung von 1–2 % zulässig, statt exakte Gleichheit zu fordern?

**Antwort**:
1. **Physische Realität**: `vm_stat` ist kein atomarer Snapshot, die Zähler werden zu unterschiedlichen Zeitpunkten erhoben
2. **Kernel-Dynamik**: Während der Erhebung kann der Kernel Speicher allozieren oder zurückgewinnen
3. **Modellwert**: Trotz der Näherung helfen die Identitäten dabei, ein **vollständiges Speichermodell** aufzubauen

```
app + purgeable + cache ≈ active + inactive + spec
```

Diese Näherung zeigt über **visuelle Hinweise mit Unterstreichung**: **derselbe physische Speicher, unterschiedliche Darstellungen auf verschiedenen Abstraktionsebenen**.

**Abwägungen im Design**:
- Präzision vs. Verständlichkeit: zugunsten des Verständnisses
- Vollständigkeit vs. Einfachheit: beides über die Schichtung (Mem/Detail/vm_stat)

### Zusammenfassung der Designprinzipien

```
┌─────────────────────────────────────────────────────────┐
│  x free Designprinzipien                                │
├─────────────────────────────────────────────────────────┤
│  1. Mittlere Ebene: Professionell < x free < Low-Level  │
│  2. Namensanker: vm_stat-Terminologie direkt verwenden  │
│  3. Begrenzte Konzepte: Nur 3 nötige neue Konzepte      │
│  4. Näherung hat Wert: Konzeptmodell > Präzision        │
│  5. Visuelles Bild: Farbe + Unterstrich = max. Dichte   │
└─────────────────────────────────────────────────────────┘
```

### Designentwicklung: vom Scheitern der Identität zur Hardware-Spalte

**Das ist kein Fehler — es ist die Geschichte eines Designwegs.**

In den frühen Versionen von `x free` haben wir uns auf eine Kernidentität verlassen, um die Korrektheit der Daten zu prüfen:
```
app + purgeable + cache = active + inactive
```

Auf einem **Mac mit 32 GiB** schien diese Gleichung „im Kern zu stimmen" — die Abweichung lag nur bei einigen hundert MiB und damit im akzeptablen Bereich. Wir schoben sie auf zeitliche Unterschiede oder dynamische Allokation im Kernel.

Als wir den Code aber auf einem **Mac mit 128 GiB** ausrollten, wurde das Problem eindeutig:
- Die Zähler von `vm_stat` summierten sich auf nur **~126 GiB**
- **Es fehlten ganze 1,9 GiB** (nicht nur ein paar hundert MiB!)
- Wäre das ein statistischer Fehler, läge die Quote bei **1,5 %** — völlig inakzeptabel

**Die Untersuchung**:
1. **Verdacht auf Rechenfehler**: AWK-Skripte geprüft, keine Überläufe oder Rundungsprobleme gefunden
2. **Verdacht auf fehlende Angaben in vm_stat**: `vm_stat` mit `sysctl hw.memsize` verglichen, bestätigt, dass letzteres tatsächlich 128 GiB liefert
3. **Entscheidender Fund**: `sysctl hw.memsize_usable` liefert **126,1 GiB**
4. **Die Wahrheit**: `hw.memsize - hw.memsize_usable = 1.9GiB` — genau die fehlende Menge

**Was ist der von der Hardware reservierte Speicher?**
```
hw.memsize          : 128.0 GiB  (Gesamter Hardware-Speicher)
hw.memsize_usable   : 126.1 GiB  (Für das OS nutzbarer Speicher)
hardware reserved   :   1.9 GiB  (Belegt durch Firmware/GPU/EFI)
```

**Wo ist dieser Speicher geblieben?**
- **Firmware-Code**: EFI/UEFI-Firmware reservierte Bereiche, die beim Booten geladen werden
- **GPU-Speicher-Mapping**: Für integrierte oder dedizierte GPUs reservierte Speicherabbildungen
- **Systemverwaltung**: Secure Enclave und andere Sicherheitsbereiche auf Apple Silicon
- **Ausrichtungs-Overhead**: Ausrichtungskosten der Großseiten-Speicherverwaltung

**Warum war es auf 32-GiB-Maschinen nicht offensichtlich?**
- 32-GiB-Maschinen reservieren etwa **0,8 GiB** (2,5 %)
- 128-GiB-Maschinen reservieren etwa **1,9 GiB** (1,5 %)
- Ähnliche Prozentsätze, aber völlig verschiedene absolute Werte (0,8 vs. 1,9)
- Auf 32 GiB ließ sich 0,8 GiB leicht als „Kernel-Overhead" abtun

**Designentscheidung: die Hardware-Spalte hinzufügen**

Dieser Fund führte dazu, dass wir der UI die Spalte `hardware` hinzugefügt haben:
- **Farbe**: Dunkles Rot — bedeutet „permanent belegt, vom OS nicht verwaltbar"
- **Position**: Linkerste Spalte — bedeutet „wird zuerst vom Gesamtwert abgezogen"
- **Zweck**: Erklärt, warum `vm_stat` nicht alle Speicher sehen kann

Das ist die Design-Philosophie von `x free`: **Komplexität nicht verdecken, sondern klar darstellen.**

## wired: spezieller Kernel-Speicher

**Die Besonderheit von wired-Speicher**:

| Typ | Kann geswappt werden | Kann komprimiert werden | Beschreibung |
|-----|----------------------|------------------------|--------------|
| **wired** | ❌ **NEIN** | ❌ **NEIN** | **Vom Kernel gesperrt, vollständig nicht rückgewinnbar** |
| compressed | ❌ Nein | ✅ Bereits komprimiert | Im Speicher bereits komprimiert |
| app | ⚠️ Teilweise | ✅ Teilweise | Der inactive-Anteil ist rückgewinnbar, lässt sich aber nicht genau unterscheiden |
| purgeable | ✅ Ja | ✅ Ja | Kann jederzeit gelöscht werden |
| cache | ✅ Ja | ✅ Ja | Datei-Cache |
| available | Nicht zutreffend | Nicht zutreffend | War ohnehin frei |

**Hinweis zur Farbe**: Rot bedeutet nur „aktuell belegt", nicht vollständig nicht rückgewinnbar. Allerdings ist `wired` tatsächlich der einzige vollständig nicht rückgewinnbare Typ, während `app` rot markiert ist und nicht zu `reusable` zählt, weil sich der rückgewinnbare Anteil nicht genau schätzen lässt.

## Design-Philosophie der UI

Das Interface von `x free` folgt dem Prinzip der **„kognitiven Schichtung"**:

1. **Erste Zeile Mem/Swap**: höchste Übersicht, beantwortet „reicht der Speicher"
2. **Detail-Ebene**: konzeptionelle Abstraktion, beantwortet „wofür wird Speicher verwendet"
3. **vm_stat-Ebene**: rohe Details, beantwortet „wie genau wird auf tiefer Ebene gezählt"

**Bedeutung von Einrückung und Leerzeilen:**
- Einrückung um 2 Spalten: schiebt den Inhalt vom Zeilenanfang weg und bildet optisch einen einheitlichen Leseblock
- Trennung durch Leerzeilen: sorgt im Wiederholungsmodus `-c` für ausreichende optische Abstände zwischen den Ausgaben

**Unterstreichung statt invertierter Darstellung:**
- Invertierte Darstellung ist zu abrupt und zieht die Aufmerksamkeit an sich
- Die Unterstreichung weist behutsam darauf hin, „das ist eine Gruppe mit mathematischen Beziehungen"

## Von vm_stat zu Detail: Umkodierung der Information

Rohe `vm_stat`-Ausgabe:
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

Nach der Umkodierung durch `x free`:
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**Der Wert der Umkodierung:**
- Von „Seitenzahlen" zu „menschenlesbaren Einheiten"
- Von „rohen Zuständen" zu „konzeptionellen Verwendungszwecken"
- Von „isolierten Zahlen" zu „farbcodierten Systemen"

Das ist die Design-Philosophie von `x free`: **das komplexe macOS-Speichermodell verständlich, ableitbar und nutzbar machen.**
