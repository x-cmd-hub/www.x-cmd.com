---
url: /de/mod/eget/html.md
---
# x eget html

HTML der GitHub-Releases-Seite auslesen, um Release-Info zu erhalten (Fallback bei API-Drosselung)


::: tip Wenn api.github.com gedrosselt ist (unauthentifiziertes Kontingent von 60 Anfragen/Stunde erschöpft), fallen die Pfade download / use / snap automatisch auf diesen HTML-Scraping-Pfad zurück.
`x eget html <repo>` ruft den Scraper direkt auf, ohne über die API zu gehen — praktisch, um zu diagnostizieren, was eget bei Drosselung tatsächlich sieht.

Spiegelt das Kommando der Community `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download` wider, verankert owner/repo aber im Muster, um Fehltreffer auf Seiten mit mehreren Repos zu vermeiden.

Die Ausgabe ist ein JSON-Objekt in derselben Form `{tag_name, assets[]}` wie im API-Pfad; digest ist leer und size ist 0 (die HTML-Seite gibt sie nicht aus).
:::


## Beispiele

Neuestes Release auslesen (ohne API)

```sh
x eget html ljh-sh/zhhz
```

Ein bestimmtes Tag auslesen

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Verwendung

```sh
x eget html [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Release-Versions-Tag angeben |
