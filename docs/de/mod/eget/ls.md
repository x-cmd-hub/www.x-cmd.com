---
url: /de/mod/eget/ls.md
---
# x eget ls

Ohne Argumente alle mit eget installierbaren Pakete aus der x install-Datenbank auflisten; mit einem Repo dessen Releases oder die Artefakte eines bestimmten Releases auflisten


::: tip `x eget ls` ohne Argumente filtert das x install-TSV auf Zeilen, deren rule-Spalte `/eget` enthält, und gibt ein 3-spaltiges TSV aus: NAME / REPO / DESCRIPTION.
Die Liste ist groß (~800 Einträge) und gut für Pipes geeignet: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## Beispiele

Alle mit eget installierbaren Pakete auflisten (aus x install)

```sh
x eget ls
```

Nach Stichwort filtern

```sh
x eget ls | grep ripgrep
```

Alle Releases eines Repos auflisten

```sh
x eget ls BurntSushi/ripgrep
```

Artefakte in einem bestimmten Release auflisten

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

GitLab-Releases auflisten

```sh
x eget ls gl:owner/repo
```

## Verwendung

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository (user/repo oder Kurzname gh:/gl:/cb:) |
| `#2` | Release-Tag (weglassen, um alle Releases aufzulisten) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--forge` | Forge angeben |
| `--limit` | Maximale Anzahl anzuzeigender Releases (Standard 20) |
| `--no-ccmd` | Cache überspringen, API-Anfrage erzwingen |
