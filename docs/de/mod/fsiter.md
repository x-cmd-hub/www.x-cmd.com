---
url: /de/mod/fsiter.md
---
# x fsiter

Dateien und Verzeichnisse mit flexiblen Filteroptionen durchsuchen und aufzählen.

Unterstützt Tiefensuche, Datei-/Ordnerfilterung und die Behandlung versteckter Dateien.

Bietet sowohl interaktive Listen als auch skriptfreundliche Abfragefunktionen.



Das Standardverhalten (ohne Unterbefehl) listet nicht versteckte Einträge im aktuellen Verzeichnis auf.


::: tip Filteroptionen für --ls:
--file: Nur Dateien anzeigen

--folder: Nur Verzeichnisse anzeigen

--hidden: Versteckte Dateien einschließen (beginnend mit .)

--hidden-only: Nur versteckte Dateien anzeigen



Diese Optionen können kombiniert werden: --file --hidden zeigt alle Dateien einschließlich versteckter.



Für Skripte verwenden Sie interne Funktionen wie --file_, --dir1_ usw.
:::


## Beispiele

Beispiel: Alle nicht versteckten Einträge im aktuellen Verzeichnis auflisten

```sh
x fsiter
```

Beispiel: Einträge im Verzeichnis /tmp auflisten

```sh
x fsiter /tmp
```

Beispiel: Verzeichnisinhalt ausdrücklich auflisten

```sh
x fsiter --ls /home
```

Beispiel: Nur Dateien auflisten (Verzeichnisse ausgeschlossen)

```sh
x fsiter --ls --file
```

Beispiel: Nur Verzeichnisse auflisten

```sh
x fsiter --ls --folder
```

Beispiel: Alle Einträge einschließlich versteckter Dateien auflisten

```sh
x fsiter --ls --hidden
```

Beispiel: Nur versteckte Dateien und Verzeichnisse auflisten

```sh
x fsiter --ls --hidden-only
```

Beispiel: Alle Dateien einschließlich versteckter auflisten

```sh
x fsiter --ls --file --hidden
```

Beispiel: Alle Verzeichnisse in /var einschließlich versteckter auflisten

```sh
x fsiter --ls --folder --hidden /var
```

Beispiel: DFS-Durchlauf von /home/user, jedes Element ausgeben (nur direkte Kinder)

```sh
x fsiter --dfs /home/user 0 0 echo
```

Beispiel: DFS mit Tiefenbegrenzung (maxdepth=2, aktuelle + 2 Ebenen)

```sh
x fsiter --dfs /home/user 0 2 echo
```

Beispiel: Anzahl der Einträge in /var/log zählen

```sh
x fsiter --filecount /var/log
```

Beispiel: Prüfen, ob ein Verzeichnis leer ist

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

Beispiel: Prüfen, ob eine dem Muster entsprechende Datei im aktuellen Verzeichnis existiert

```sh
x fsiter --exist .bashrc && echo "Found"
```

Beispiel: Alle Dateien (inklusive versteckter) in /etc zählen

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

Beispiel: DFS mit Tiefenbegrenzung 1, Dateiinhalte ausgeben (aktuelles Verzeichnis + Unterverzeichnisse)

```sh
x fsiter --dfs . 0 1 cat
```

Beispiel: Versteckte Konfigurationsdateien mit Begrenzung auflisten

```sh
x fsiter --ls --hidden ~/.config | head -20
```

Beispiel: Ausführbare Dateien in /usr/bin zählen

```sh
x fsiter --filecount /usr/bin
```

Beispiel: Dem Muster entsprechende Dateien prüfen und verarbeiten

```sh
x fsiter --exist config && cat config*
```

Beispiel: Protokolldateien mit Details auflisten

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

Beispiel: MD5 aller Quelldateien berechnen

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

Beispiel: Dateiinformationen mit Tiefenbegrenzung abrufen (maxdepth=2)

```sh
x fsiter --dfs /home 0 2 stat
```

Beispiel: Verzeichnis nur löschen, wenn es leer ist

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

Beispiel: Versteckte Verzeichnisse zählen

```sh
x fsiter --ls --folder --hidden | wc -l
```

Beispiel: Dateianzahl in einer Datei speichern

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

Beispiel: Alle .sh-Dateien im aktuellen Verzeichnis auflisten

```sh
x fsiter --glob . "*.sh"
```

Beispiel: Alle .conf-Dateien in /etc auflisten

```sh
x fsiter --glob /etc "*.conf"
```

Beispiel: Alle .c- und .h-Dateien auflisten

```sh
x fsiter --glob . "*.[ch]"
```

Beispiel: Einträge mit test_ im Verzeichnis src auflisten

```sh
x fsiter --glob src "test_*"
```

Beispiel: Alle .log-Dateien per Glob-Match löschen

```sh
x fsiter --glob . "*.log" | xargs rm
```

Beispiel: Inhalt von cron/default/ auflisten (abschließendes / trifft nur Verzeichnisse)

```sh
x fsiter --glob . "cron/default/"
```

Beispiel: Mehrstufiger Glob - crontab.tsv in einem beliebigen job-Unterverzeichnis finden

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

Beispiel: Mehrstufiger Glob - crontab.tsv zwei Ebenen tief in beliebigen Pfaden finden

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fsiter --ls](/de/mod/fsiter/--ls.md) | Verzeichnisinhalt mit Filteroptionen auflisten (Standard, wenn kein Unterbefehl angegeben ist) |
| [x fsiter --dfs](/de/mod/fsiter/--dfs.md) | Tiefensuche (DFS) durch den Verzeichnisbaum |
| [x fsiter --filecount](/de/mod/fsiter/--filecount.md) | Anzahl der Einträge in einem Verzeichnis zählen |
| [x fsiter --dirempty](/de/mod/fsiter/--dirempty.md) | Prüfen, ob ein Verzeichnis leer ist (gibt 0 zurück, wenn leer, sonst 1) |
| [x fsiter --exist](/de/mod/fsiter/--exist.md) | Prüfen, ob im aktuellen Verzeichnis eine Datei/ein Verzeichnis mit passendem Muster existiert |
| [x fsiter --count_](/de/mod/fsiter/--count_.md) | Anzahl der passenden Dateien über die Variable x_ zurückgeben (sucht *pattern* im aktuellen Verzeichnis) |
| [x fsiter --glob](/de/mod/fsiter/--glob.md) | Einträge auflisten, die in einem angegebenen Verzeichnis dem Glob-Muster entsprechen |
| [x fsiter --file_](/de/mod/fsiter/--file_.md) | [Skript] Alle Dateien abrufen (zeilengetrennt, über x_) |
| [x fsiter --file1_](/de/mod/fsiter/--file1_.md) | [Skript] Nur die erste Datei abrufen (über x_) |
| [x fsiter --file01_](/de/mod/fsiter/--file01_.md) | [Skript] Datei nur abrufen, wenn genau eine existiert (über x_) |
| [x fsiter --dir_](/de/mod/fsiter/--dir_.md) | [Skript] Alle Verzeichnisse abrufen (zeilengetrennt, über x_) |
| [x fsiter --dir1_](/de/mod/fsiter/--dir1_.md) | [Skript] Nur das erste Verzeichnis abrufen (über x_) |
| [x fsiter --dir01_](/de/mod/fsiter/--dir01_.md) | [Skript] Verzeichnis nur abrufen, wenn genau eines existiert (über x_) |
