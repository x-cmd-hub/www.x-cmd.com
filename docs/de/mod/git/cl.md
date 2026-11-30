---
url: /de/mod/git/cl.md
---
# x git cl

Schlankes Klonen, große LFS-Dateien überspringen (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` ist eine schlanke Version von `clone` und setzt GIT_LFS_SKIP_SMUDGE=1, um LFS-Dateien zu überspringen.
Gut geeignet, um Repository-Code ohne große Dateien schnell zu durchsuchen.

Für das vollständige Klonen (einschließlich LFS-Dateien) verwende `clone`.
:::


## Beispiele

Beispiel: GitHub-Repository schlank klonen, LFS überspringen

```sh
x git cl :gh/x-cmd/x-cmd
```

## Verwendung

```sh
x git cl <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Pfad oder URL (unterstützt :gh/:gt/:gl-Kürzel) |
| `#2` | Verzeichnis |
