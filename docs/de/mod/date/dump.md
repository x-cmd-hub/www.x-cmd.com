---
url: /de/mod/date/dump.md
---
# x date dump

Aktuelle Uhrzeit oder einen Zeitstempel formatieren; --&lt;fmt&gt; ist standardmäßig ISO, wenn es weggelassen wird

## Beispiele

Beispiel: Aktuelle Uhrzeit im ISO-Format ausgeben (Standard bei dump)

```sh
x date dump
```

Beispiel: ISO-Format für die aktuelle Zeit explizit anfordern

```sh
x date dump --iso
```

Beispiel: ISO-Format mit UTC-Nullzeitzone

```sh
x date dump --iso0
```

Beispiel: String-Format, geeignet für Dateinamen

```sh
x date dump --str
```

Beispiel: Variablenname-Format

```sh
x date dump --varname
```

Beispiel: UTC-Variablenname-Format (ohne Zeitzonenoffset)

```sh
x date dump --varname0
```

Beispiel: kurze UTC-ID

```sh
x date dump --vlid
```

Beispiel: Ausgabe im RFC-3339-Format

```sh
x date dump --rfc
```

Beispiel: Email-Header-Format (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

Beispiel: Ausgabe mit einem benutzerdefinierten strftime-ähnlichen Format

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Beispiel: Ausgabe im Go-Zeitformat

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

Beispiel: Zeitstempel in ISO umwandeln (Sekunden/Millisekunden/Dezimal)

```sh
x date dump --iso 1743038674
```

Beispiel: Zeitstempel in ein String-Format umwandeln

```sh
x date dump --str 1743038674
```

Beispiel: Zeitstempel in das Variablenname-Format umwandeln

```sh
x date dump --varname 1743038674
```

Beispiel: Zeitstempel in eine kurze UTC-ID umwandeln

```sh
x date dump --vlid 1743038674
```

Beispiel: Zeitzonenoffset für die Ausgabe angeben

```sh
x date dump --offset '+0000' --iso
```

Beispiel: 1 Tag zur aktuellen Zeit addieren und dann formatieren

```sh
x date dump -v 1d --iso
```

Beispiel: Umgekehrt, rohe Epoch-Sekunden ausgeben

```sh
x date dump --second 1743038674
```

## Verwendung

```sh
x date dump [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Optionaler Zeitstempel (Sekunden/Millisekunden/Dezimal); ohne Angabe wird die aktuelle Zeit verwendet |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--iso` | ISO-Format YYYY-MM-DDThh:mm:ss+tz |
| `--str` | String-Format YYYY-MM-DD_hh:mm:ss+tz (geeignet für Dateinamen) |
| `--varname` | Variablenname-Format YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | kurze UTC-ID YYMMDD_hhmmss (variable length ID) |
| `--rfc` | RFC-3339-Format YYYY-MM-DD hh:mm:ss+tz (ISO 8601 kompatibel, durch Leerzeichen getrennt) |
| `--email` | Email-Header-Format (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | Benutzerdefinierte strftime-Formatzeichenfolge; unterstützt %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Go-Zeitformat (Referenz 2006-01-02 15:04:05 MST); wird automatisch in --fmt übersetzt |
| `--offset` | Expliziter Zeitzonenoffset (z. B. +0800 / -0500 / +0000); standardmäßig die Systemzeitzone, wenn weggelassen |
| `--second` | Umgekehrt: rohe Epoch-Sekunden ausgeben (andere --&lt;fmt&gt;-Flags erzeugen Datumsstrings) |
| `-v` | Zeitdelta anwenden (humantime-Einheiten: 1d/2h/30m/1y1mo oder einfache Sekunden), dann formatieren |
