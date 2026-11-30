---
url: /de/mod/rm/cookbook-1.md
---

# x rm - Sichereres und flexibleres Dateilöschen

Der Befehl `rm` ist in Linux/Unix-Systemen ein Grundwerkzeug, um Dateien und Verzeichnisse zu löschen. Allerdings lässt sich mit dem nativen `rm` einmal gelöschte Daten meist nur noch schwer wiederherstellen – du musst also besonders vorsichtig arbeiten. Das `rm`-Modul von `x-cmd` erweitert den nativen `rm`-Befehl und liefert sichereres und flexibleres Dateilöschen, besonders geeignet für Szenarien mit höheren Anforderungen an die Datensicherheit.

## Kernfunktionen

::::ul
:::li Leere Dateien filtern (`x rm -e`)
Mit `x rm -e` oder `x rm --empty` kannst du nur leere Dateien (Dateien mit 0 Byte) löschen. Das ist sehr praktisch, wenn du temporäre Dateien und Logdateien aufräumen willst, ohne versehentlich wichtige Daten zu löschen. Du kannst die Option mit anderen `rm`-Optionen kombinieren, `x rm -e -r /tmp/logs` löscht zum Beispiel rekursiv alle leeren Dateien und leeren Verzeichnisse unter `/tmp/logs`.
:::

:::li Pipe-Modus (`x rm -` oder `x rm --pipe`)
`x rm -` oder `x rm --pipe` aktiviert den Pipe-Modus: Du kannst Dateilisten von der Standardeingabe (stdin) einlesen und löschen. So lässt sich `x rm` mit anderen Befehlen kombinieren, um komplexere Stapel-Löschungen zu erledigen. `find . -name "*.bak" | x rm -` löscht zum Beispiel alle Dateien mit der Endung `.bak` im aktuellen Verzeichnis. Im Pipe-Modus teilt `x rm` die Eingabe nach Zeilen auf und interpretiert jede Zeile als Dateipfad.
:::

:::li Vollständig kompatibel mit dem nativen `rm`-Befehl
`x rm` ist vollständig mit allen Befehlen und Optionen des nativen `rm` kompatibel, du kannst `x rm` also genauso verwenden wie das native `rm`. `x rm -r /path/to/directory` hat zum Beispiel dieselbe Wirkung wie `rm -r /path/to/directory`.
:::
::::

## Detaillierte Anwendungsbeispiele

1.  **Eine einzelne Datei löschen**:

    ```bash
    x rm file.txt
    ```

    Damit wird die Datei mit dem Namen `file.txt` gelöscht.

2.  **Mehrere Dateien löschen**:

    ```bash
    x rm file1.txt file2.txt file3.txt
    ```

    Damit werden die drei Dateien `file1.txt`, `file2.txt` und `file3.txt` gelöscht.

3.  **Verzeichnis samt Inhalt rekursiv löschen**:

    ```bash
    x rm -r directory
    ```

    Damit wird das Verzeichnis mit dem Namen `directory` samt allen Unterverzeichnissen und Dateien gelöscht.

4.  **Datei ohne Bestätigungsabfrage erzwungen löschen**:

    ```bash
    x rm -f file.txt
    ```

    Damit wird `file.txt` erzwungen gelöscht, auch wenn die Datei schreibgeschützt ist, und zwar ohne jede Abfrage.

5.  **Nur leere Dateien löschen**:

    ```bash
    x rm -e file1.txt file2.txt
    ```

    Damit werden `file1.txt` und `file2.txt` gelöscht, wenn sie leer sind; sind die Dateien nicht leer, bleiben sie erhalten.
    Falls file1.txt nicht existiert, wird eine Warnung ausgegeben: `rm:warn "File not found -> file1.txt`

6.  **Dateiliste von der Standardeingabe lesen und löschen**:

    ```bash
    echo "file1.txt\nfile2.txt" | x rm -
    ```

    Damit werden die beiden Dateien `file1.txt` und `file2.txt` gelöscht.

7.  **Mit dem Befehl `find` kombinieren, um bestimmte Dateien zu löschen**:

    ```bash
    find . -name "*.log" -print0 | x args -0 x rm -f --
    ```
    Oder einfacher
    ```bash
    find . -name "*.log" | x rm --pipe
    ```

    Damit werden alle Dateien mit der Endung `.log` im aktuellen Verzeichnis gelöscht.

8.  **Große Mengen an Dateien löschen (optimiert)**
    ```bash
    find . -name "*.log" | x rm -
    ```
    Beim Löschen großer Dateimengen kann der Pipe-Modus das Problem zu langer Kommandozeilenargumente vermeiden. `x rm` verarbeitet die eingelesenen Dateilisten intern schubweise.

## FAQ

::::ul
:::li Was ist der Unterschied zwischen `x rm` und dem nativen `rm`?
`x rm` ist eine erweiterte Version von `rm`, die vor allem das Filtern leerer Dateien und den Pipe-Modus hinzufügt, dabei aber vollständig mit allen Funktionen des nativen `rm` kompatibel bleibt.
:::

:::li Unterstützt `x rm` einen Papierkorb?
`x rm` bietet selbst keine Papierkorb-Funktion. Wenn du einen Papierkorb brauchst, solltest du andere Werkzeuge wie `trash-cli` in Betracht ziehen.
:::

:::li Wie vermeide ich versehentlich gelöschte Dateien?
- Nutze `x rm -e`, um nur leere Dateien zu löschen.
- Prüfe die Dateiliste sorgfältig, bevor du Löschbefehle ausführst.
- Sichere wichtige Daten regelmäßig.
:::
::::

## Zusammenfassung

Das `rm`-Modul von `x-cmd` erhöht die Sicherheit und Flexibilität des `rm`-Befehls, indem es Funktionen wie das Filtern leerer Dateien und den Pipe-Modus bereitstellt. Ob bei der täglichen Dateiverwaltung oder beim Schreiben komplexer Skripte – `x rm` kann dein verlässlicheres und effizienteres Werkzeug sein. Wir hoffen, dass dieser Leitfaden dir den schnellen Einstieg in `x rm` erleichtert und du deine Dateien sicher und effizient verwaltest!
