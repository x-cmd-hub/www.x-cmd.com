---
url: /de/mod/hashdir.md
---
# x hashdir

Berechnet einen kryptografischen Hashwert des Verzeichnisinhalts, indem

alle Dateien und Unterverzeichnisse rekursiv durchlaufen werden. Die

Ausgabe enthält den Hashwert und den relativen Pfad jeder Datei, sodass

Sie die Integrität des Verzeichnisses überprüfen oder Änderungen über

die Zeit erkennen können.



Standardalgorithmus ist MD5, sofern nicht angegeben.


::: tip Ausgabeformat: "&lt;hash&gt; &lt;relativer_Pfad&gt;"
Verzeichnisse werden ohne Hashwert aufgeführt (nur Pfad)

Dateien werden alphabetisch sortiert, um konsistente Ausgaben zu gewährleisten
:::


## Beispiele

Beispiel: MD5-Hash des Verzeichnisinhalts berechnen (Standardalgorithmus)

```sh
x hashdir /path/to/dir
```

Beispiel: MD5-Hash des Verzeichnisses berechnen

```sh
x hashdir --md5 /path/to/dir
```

Beispiel: SHA1-Hash des Verzeichnisses berechnen

```sh
x hashdir --sha1 /path/to/dir
```

Beispiel: SHA256-Hash des Verzeichnisses berechnen

```sh
x hashdir --sha256 /path/to/dir
```

Beispiel: SHA384-Hash des Verzeichnisses berechnen

```sh
x hashdir --sha384 /path/to/dir
```

Beispiel: SHA512-Hash des Verzeichnisses berechnen

```sh
x hashdir --sha512 /path/to/dir
```

Beispiel: Verzeichnis-Hash zur späteren Vergleichbarkeit in eine Datei speichern

```sh
x hashdir --sha1 ./project > project.sha1
```

Beispiel: Aktuellen Verzeichnis-Hash mit erwarteten Werten vergleichen

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Beispiel: Baseline-Hash für die Versionskontrolle erstellen

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

Beispiel: SHA512-Hash des Web-Verzeichnisses berechnen

```sh
x hashdir --sha512 /var/www
```

Beispiel: Hash des Konfigurationsverzeichnisses berechnen

```sh
x hashdir --sha256 /etc/nginx
```

Beispiel: Hashes des aktuellen Verzeichnisses nach Dateiname sortiert auflisten

```sh
x hashdir --md5 . | sort
```

Beispiel: Hash des Backup-Verzeichnisses berechnen und speichern

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

Beispiel: Quellcode- und Distributionsverzeichnis vergleichen

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

Beispiel: Verzeichnisänderungen in git verfolgen

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Verwendung

```sh
x hashdir [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--md5` |  | Verzeichnis-Hash mit dem MD5-Algorithmus berechnen (Standard) |
| `--sha1` |  | Verzeichnis-Hash mit dem SHA1-Algorithmus berechnen |
| `--sha256` |  | Verzeichnis-Hash mit dem SHA256-Algorithmus berechnen |
| `--sha384` |  | Verzeichnis-Hash mit dem SHA384-Algorithmus berechnen |
| `--sha512` |  | Verzeichnis-Hash mit dem SHA512-Algorithmus berechnen |
