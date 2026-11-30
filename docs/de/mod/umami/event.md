---
url: /de/mod/umami/event.md
---
# x umami event

Ereignisdaten abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Ermittelt die Anzahl der Website-Ereignis- und Feldschlüsseldatensätze innerhalb eines bestimmten Zeitbereichs |
| [x umami event field](#x-umami-event-field) | Ermittelt die Anzahl der Feldschlüssel- und Wertdatensätze der Website innerhalb eines bestimmten Zeitbereichs |
| [x umami event stat](#x-umami-event-stat) | Ermittelt zusammengefasste Website-Ereignisse, -Felder und -Datensätze innerhalb eines bestimmten Zeitbereichs |


### x umami event ls

Ermittelt die Anzahl der Website-Ereignis- und Feldschlüsseldatensätze innerhalb eines bestimmten Zeitbereichs


- **Beispiele**:

Ereignisliste abrufen (Standard: interaktive Tabelle)

```sh
x umami event ls x-cmd
```

Ereignisse im CSV-Format abrufen

```sh
x umami event ls x-cmd --csv
```

Ereignisse im JSON-Format abrufen

```sh
x umami event ls x-cmd --raw
```

Ereignisse im Zeitbereich abrufen

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Nach Ereignisnamen filtern

```sh
x umami event ls x-cmd --event pageview
```

- **Verwendung**:

```sh
x umami event ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |


### x umami event field

Ermittelt die Anzahl der Feldschlüssel- und Wertdatensätze der Website innerhalb eines bestimmten Zeitbereichs


- **Beispiele**:

Ereignisfeldstatistiken abrufen (Standard: interaktive Tabelle)

```sh
x umami event field x-cmd
```

Feldstatistiken im CSV-Format abrufen

```sh
x umami event field x-cmd --csv
```

Feldstatistiken im JSON-Format abrufen

```sh
x umami event field x-cmd --raw
```

Feldstatistiken im Zeitbereich abrufen

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Verwendung**:

```sh
x umami event field <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |


### x umami event stat

Ermittelt zusammengefasste Website-Ereignisse, -Felder und -Datensätze innerhalb eines bestimmten Zeitbereichs


- **Beispiele**:

Zusammenfassung der Ereignisstatistiken abrufen

```sh
x umami event stat x-cmd
```

Statistiken im JSON-Format abrufen

```sh
x umami event stat x-cmd --json
```

Statistiken im Zeitbereich abrufen

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Verwendung**:

```sh
x umami event stat <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |
