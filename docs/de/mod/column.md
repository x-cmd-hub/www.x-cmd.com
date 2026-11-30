---
url: /de/mod/column.md
---
# x column

awk-Neuentwicklung von GNU `column`, 100% kompatibel — durch Trennzeichen getrennten Text in eine Tabelle ausrichten oder Zeilen nebeneinander anordnen; die Titelzeile wird auf dem Terminal automatisch invertiert; der Tabellenmodus unterstützt Farben pro Spalte und Unterstreichung alle N Zeilen


::: tip
Direkt wie `column` verwenden: `x column -t -s : file` entspricht GNU `column -t -s : file`, Optionen zuerst
:::

::: tip
`--tsv` ist eine Kurzform für `-t -s $'\t'`; `--csv` führt die Eingabe zuerst durch `x tsv fromcsv` und tabelliert sie dann als TSV, inklusive korrekter Behandlung quotierter Felder
:::

::: tip
Standardtrenner ist Leerraum, wobei aufeinanderfolgende Leerzeichen zusammengefasst werden (wie bei GNU column); mit -n bleiben leere Zellen erhalten
:::

::: tip
Ohne -t greift der Füllmodus: jede Zeile ist ein Eintrag, der innerhalb von `-c <width>` in nebeneinanderliegende Spalten angeordnet wird (Standard: Terminalbreite, sonst 80); ideal für `ls | x column`
:::

::: tip
Die Einfärbung ist tty-abhängig: Die Titelzeile (Zeile 1) wird bei Ausgabe auf ein Terminal in invertierten Farben dargestellt (`\033[7m...\033[0m`), beim Pipe-Betrieb kommen reine Bytes — so bleibt `... | grep` sauber
:::

::: tip
NO_COLOR=1 zum Abschalten, --color zum erzwungenen Einschalten, --no-color zum erzwungenen Abschalten
:::

::: tip
Rein unter der Haube Shell + awk: das Parsing erfolgt in lib/main, die Ausrichtung und Farbgebung in lib/awk/table.awk und lib/awk/fill.awk
:::

::: tip
Ideal für Umgebungen ohne `column` (BusyBox-Container, Alpine-Images, minimales Rootfs): Läuft, solange dash + awk vorhanden sind, ohne weitere Abhängigkeiten
:::


## Beispiele

Beispiel: Die TSV-Form von /etc/passwd in eine Tabelle umwandeln

```sh
x passwd --tsv | x column --tsv
```

Beispiel: Die Ausgabe von epoch river tabellieren (per Pipe automatisch TSV)

```sh
x epoch river | x column --tsv
```

Beispiel: CSV-Ausgabe tabellieren (--csv übernimmt die Behandlung quotierter Felder intern)

```sh
x csv file.csv | x column --csv
```

Beispiel: Die Ausgabe von `ps` tabellieren (Standard: Leerraum, Folgen werden zusammengefasst)

```sh
ps -eo pid,user,comm | x column -t
```

Szenario: Ohne -t: Die Ausgabe von `ls` in nebeneinanderliegenden Spalten anordnen (an Terminalbreite angepasst)

```sh
ls | x column
```

Szenario: Einfarbige Ausgabe erzwingen (folgt der NO_COLOR-Konvention)

```sh
NO_COLOR=1 x column -t -s : file
```

Szenario: Farben erzwingen und zur Seitennavigation an `less -R` leiten

```sh
x column -t -s : --color file | less -R
```

## Verwendung

```sh
x column
```