---
url: /de/mod/eget/extract.md
---
# x eget extract

Binärdatei aus einem lokalen Archiv entpacken

## Beispiele

In das aktuelle Verzeichnis entpacken

```sh
x eget extract ./rg-14.1.0.tar.gz
```

In ein bestimmtes Verzeichnis entpacken

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

Eine bestimmte Datei über einen Namens-Glob entpacken

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

Alles im Archiv entpacken

```sh
x eget extract --all ./archive.tar.gz
```

## Verwendung

```sh
x eget extract
```