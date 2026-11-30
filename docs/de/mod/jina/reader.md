---
url: /de/mod/jina/reader.md
---
# x jina reader

Website-Daten abrufen

## Beispiele

Den Inhalt der x-cmd-Website abrufen, im Markdown-Format zurückgegeben

```sh
x jina reader https://x-cmd.com
```

Den Inhalt der x-cmd-Website abrufen, im HTML-Format zurückgegeben

```sh
x jina reader --html https://x-cmd.com
```

Den Inhalt der x-cmd-Website abrufen, ohne den Cache lokal oder auf dem Server zu verwenden

```sh
x jina reader --nocache https://x-cmd.com
```

## Verwendung

```sh
x jina reader|r [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website-URL |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--html` | Die Ergebnisse im HTML-Format ausgeben |
| `--txt` | Die Ergebnisse im txt-Format ausgeben |
| `--md` | Die Ergebnisse im Markdown-Format ausgeben |
| `--nocache` | Ohne den Cache lokal und auf dem Server zu verwenden |
| `--screenshot` | Den Screenshot ausgeben |
| `--imagecaption` | Den Inhalt der Bilder auf der Website beschreiben |
