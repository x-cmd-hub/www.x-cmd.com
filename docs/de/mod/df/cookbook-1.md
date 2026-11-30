---
url: /de/mod/df/cookbook-1.md
---

# x df - Dein Meister in der Festplattenverwaltung

Bei der täglichen Systemverwaltung unter Linux oder macOS ist der Befehl `df` (disk free) unser erster Ansprechpartner, wenn wir den Plattenplatz des Dateisystems prüfen wollen. Manchmal wollen wir aber nicht nur wissen, wie viel Platz belegt ist, sondern auch die Mount-Attribute dieser Partitionen verstehen. Der Befehl `x df` kommt hier ins Spiel – er verbindet geschickt die Ausgabe des klassischen `df`-Befehls mit der des `mount`-Befehls und liefert dir eine umfassendere und besser lesbare Sicht auf die Festplatteninformationen.

`x df` verbessert nicht nur die Anzeige der Informationen, sondern unterstützt auch mehrere Ausgabeformate: interaktive TUI-Anwendungen, CSV- und TSV-Formate sowie die rohe `df`-Ausgabe. Schauen wir uns seine kräftigen Features gemeinsam an!

## Smarte Standard-Erfahrung: `x df`

Wenn du `x df` direkt ausführst, zeigt es seine "smarte" Seite:

:::: ul
::: li **Stdout ist eine TUI**
Startet eine interaktive TUI, in der du Partitionen durchsuchen kannst: Dateisystem, Typ, Größen, Belegung, **Mounted_path**, **Mounted_attr** und mehr.
:::
::: li **Stdout wird umgeleitet oder weitergeleitet**
Verwendet für Skripte und nachgelagerte Textverarbeitung standardmäßig TSV.
:::
::::

```sh
x df
```

Der eigentliche Vorteil dieses Befehls: Er ist nicht bloß ein einfacher Wrapper für `df`. Zusätzlich führt er den Befehl `mount` aus, wertet dessen Ausgabe aus und hängt die Mount-Optionen (wie `rw`, `noatime`, `nodiratime` usw.) je Partition übersichtlich an die Ergebnisse an – so bekommst du ein klares Bild von den Eigenschaften der Partitionen.

![df.1_1](/de/image/mod/df.1_1.webp)

::: tip
**Beschreibung der Kopfzeile:**
Je nach Betriebssystem unterscheiden sich die von `x df` ausgegebenen Kopfzeilen leicht, um sich an die Besonderheiten des jeweiligen `df`-Befehls anzupassen:

- **Linux / Windows:** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS:** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## CSV-Formatausgabe: `x df --csv`

Für alle, die die Festplatteninformationen in Tabellenkalkulationen (wie Excel, Google Sheets, LibreOffice Calc) importieren oder als Eingabe für andere Datenverarbeitungsprogramme verwenden wollen, ist das CSV-Format (Comma-Separated Values) zweifellos die beste Wahl.

Mit dem Befehl `x df --csv` bekommst du ganz leicht die kommagetrennten Informationen zu den Festplattenpartitionen. Jede Zeile steht für eine Partition, die Felder sind durch Kommas getrennt und enthalten zusätzlich die vom Befehl `mount` gelieferten Mount-Attribute.

```sh
x df --csv
```

![df.1_2](/de/image/mod/df.1_2.webp)

Damit werden Datenanalyse und Berichterstellung denkbar einfach.

## TSV-Formatausgabe: `x df --tsv`

Das TSV-Format (Tab-Separated Values) ist ein weiteres beliebtes Klartext-Format für den Datenaustausch, besonders in Kommandozeilenwerkzeugen und Skripten, weil es Feldwerte mit Kommas meist besser verkraftet.

Der Befehl `x df --tsv` gibt die Festplatteninformationen tabulatorgetrennt aus. Wie schon erwähnt, ist das auch das Standardformat, wenn `x df` in eine nicht-interaktive Umgebung ausgibt.

```sh
x df --tsv
```

![df.1_3](/de/image/mod/df.1_3.webp)

Dieses Format eignet sich sehr gut für die Weiterverarbeitung mit Standard-Unix-Werkzeugen wie `awk`, `cut`, `sort` usw.

## Rohdatenausgabe: `x df --raw`

Manchmal brauchst du die roheste Ausgabe des Systembefehls `df`, willst sie aber halbwegs strukturiert haben, etwa sortiert nach dem Namen des Dateisystems. Die Option `x df --raw` ist genau dafür gedacht.

Sie führt den eingebauten `df`-Befehl des Systems aus (unter Linux meist `df -aTh`, unter macOS `df -aYkh`, sofern du nicht die Option `--numeric` verwendest) und sortiert dann die Ausgabe (außer der Kopfzeile).

```sh
x df --raw
```

![df.1_4](/de/image/mod/df.1_4.webp)

Diese Option liefert dir eine saubere, sortierte Basisausgabe von `df` – praktisch für eigene Analysen oder um schnell einen Blick auf die Rohdaten zu werfen.

---

`x df` erweitert unsere Möglichkeiten, den Plattenplatz anzusehen und zu verwalten, erheblich, indem es die Informationen von `df` und `mount` zusammenführt und flexible Ausgabeoptionen anbietet. Ob interaktives Erkunden, Skript-Automatisierung oder der Import von Daten zur Analyse – `x df` liefert bequeme und effiziente Lösungen. Probiere es jetzt aus und erlebe den Komfort!
