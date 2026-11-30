---
url: /de/mod/umami/session.md
---
# x umami session

Sitzungsbezogene Vorgänge

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | Website-Sitzungsstatistiken abrufen |


### x umami session stat

Website-Sitzungsstatistiken abrufen


- **Beispiele**:

Sitzungsstatistiken abrufen (Standard: interaktive Tabelle)

```sh
x umami session stat x-cmd
```

Sitzungsstatistiken im JSON-Format abrufen

```sh
x umami session stat x-cmd --json
```

Sitzungsstatistiken im Zeitbereich abrufen

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

Sitzungsstatistiken nach Land filtern

```sh
x umami session stat x-cmd --country CN
```

Sitzungsstatistiken nach Betriebssystem filtern

```sh
x umami session stat x-cmd --os linux
```

Sitzungsstatistiken nach Browser filtern

```sh
x umami session stat x-cmd --browser chrome
```

Sitzungsstatistiken nach Gerät filtern

```sh
x umami session stat x-cmd --device mobile
```

Sitzungsstatistiken nach URL filtern

```sh
x umami session stat x-cmd --url /page
```

Sitzungsstatistiken nach Referrer filtern

```sh
x umami session stat x-cmd --referrer google.com
```

- **Verwendung**:

```sh
x umami session stat <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;websiteId&gt; |
