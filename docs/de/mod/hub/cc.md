---
url: /de/mod/hub/cc.md
---
# x hub cc

Skripte in der Cloud in Binärdateien kompilieren (unterstützt Go, Gop, Zig), standardmäßig in das aktuelle Verzeichnis herunterladen

## Beispiele

Ein Skript in der Cloud kompilieren, die Binärdatei wird in das aktuelle Verzeichnis heruntergeladen

```sh
x hub cc <file>
```

Kompilieren und in einen angegebenen Pfad ausgeben

```sh
x hub cc -o <output_path> <file>
```

Kompilieren und in den Systempfad installieren

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Verwendung

```sh
x hub cc <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der zu kompilierenden Skriptdatei |
