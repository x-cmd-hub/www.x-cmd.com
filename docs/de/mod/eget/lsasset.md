---
url: /de/mod/eget/lsasset.md
---
# x eget lsasset

Assets eines Releases als einheitliches JSON ausgeben (ohne Asset-Auswahl-Pipeline)


::: tip Teilt sich den Datenerfassungspfad mit `x eget download` (HTML-Fallback bei API-Fehler), überspringt jedoch Manifest-Abgleich und Asset-Bewertung – rohes Release-JSON direkt aus.
Nutze es, um in `jq` / x-cmd-Werkzeuge einzuspeisen, um zu debuggen, was eget tatsächlich sieht, oder um ein übergeordnetes Skript die Filterung übernehmen zu lassen.

Unterschied zu `x eget html`: `html` überspringt die API und scrapt nur HTML (Diagnose), `lsasset` versucht zuerst die API und fällt zurück – für den Alltag bevorzugt.

Die Ausgabeform ist unabhängig von der Quelle (API vs. HTML) immer `{tag_name, assets:[{name, browser_download_url, size, digest}]}`.
:::


## Beispiele

Alle Assets des neuesten Releases auflisten

```sh
x eget lsasset BurntSushi/ripgrep
```

Assets für einen bestimmten Tag auflisten

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

An jq weiterleiten, um Dateinamen zu extrahieren

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Verwendung

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Versionstag des Releases angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--pre-release` | Vorabversionen zulassen (nur wenn --tag nicht angegeben ist) |
