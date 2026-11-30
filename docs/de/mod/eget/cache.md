---
url: /de/mod/eget/cache.md
---
# x eget cache

Einheitliche Verwaltung der eget-Caches (roharchive + entpackte Snap-Binärdateien)


::: tip eget führt zwei Caches:
- `cache/<owner>--<repo>/<version>/<asset>` – roh heruntergeladenes Archiv, SHA-256-verifiziert.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` – entpackte, sofort ausführbare Binärdatei.

`snap` / `use` / `upgrade` teilen sich den Snap-Cache; `download` nutzt standardmäßig den Archiv-Cache.
:::

::: tip `clear` verwendet andere Regeln: Archiv behält N Versionen pro Repo (Standard 5); Snap behält nur `.default-version` (den aktiven Binär).
Die Snap-Standardversion ist durch `clear` geschützt – um sie zu löschen, `rm <owner/repo>` oder `purge` verwenden.
:::


## Beispiele

Alle Cache-Einträge auflisten (Spalten KIND / REPO / VERSION / BYTES)

```sh
x eget cache ls
```

Pfad und Größe der drei Caches anzeigen (archive / snap / use list)

```sh
x eget cache info
```

Leeren: archive behält 5 Versionen pro Repo; snap behält nur .default-version

```sh
x eget cache clear 5
```

Archiv- + Snap-Cache eines Repos entfernen

```sh
x eget cache rm jqlang/jq
```

Nach URL entfernen (entspricht owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

Alles löschen (nicht umkehrbar)

```sh
x eget cache purge
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | Archiv- + Snap-Cache-Einträge auflisten (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Pfad und Größe der drei Caches anzeigen |
| [x eget cache clear](#x-eget-cache-clear) | Alte Versionen beschneiden (archive behält N pro Repo, Standard 5; snap behält .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Beide Caches löschen (nicht umkehrbar) |
| [x eget cache rm](#x-eget-cache-rm) | Ein einzelnes Repo aus beiden Caches entfernen |


### x eget cache ls

Archiv- + Snap-Cache-Einträge auflisten (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Beispiele**:

Alle Cache-Einträge auflisten

```sh
x eget cache ls
```

Die ersten Einträge anzeigen

```sh
x eget cache ls | head
```

- **Verwendung**:

```sh
x eget cache ls
```

### x eget cache info

Pfad und Größe der drei Caches anzeigen


- **Beispiele**:

Pfad und Größe von archive / snap / use list anzeigen

```sh
x eget cache info
```

- **Verwendung**:

```sh
x eget cache info
```

### x eget cache clear

Alte Versionen beschneiden (archive behält N pro Repo, Standard 5; snap behält .default-version)


- **Beispiele**:

Leeren: archive behält 5 Versionen pro Repo; snap behält nur .default-version

```sh
x eget cache clear 5
```

Alle Archive entfernen, snap behält nur .default-version

```sh
x eget cache clear 0
```

- **Verwendung**:

```sh
x eget cache clear
```

### x eget cache purge

Beide Caches löschen (nicht umkehrbar)


- **Beispiele**:

Alles löschen (nicht umkehrbar; die nächste use/snap lädt erneut herunter)

```sh
x eget cache purge
```

- **Verwendung**:

```sh
x eget cache purge
```

### x eget cache rm

Ein einzelnes Repo aus beiden Caches entfernen


- **Beispiele**:

Nach owner/repo entfernen

```sh
x eget cache rm jqlang/jq
```

Nach URL entfernen (entspricht owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Verwendung**:

```sh
x eget cache rm
```