---
url: /de/mod/uuid.md
---
# x uuid

UUIDs (Universally Unique Identifiers) generieren, einschließlich der Formate UUIDv4 und UUIDv7. UUIDv7 ist zeitgeordnet (RFC 9562, 2024) und bietet natürliche Sortierbarkeit sowie eine bessere Datenbank-Index-Lokalität als UUIDv4.


::: tip
Dieses Modul wurde aus `x rand uuid` ausgegliedert (seit v0.8.13); `x rand uuid` verweist nun auf `x uuid`
:::

::: tip
Verwenden Sie v4 (`x uuid get`) für stärkere Zufälligkeit und Zeitstempelverbergung; nutzen Sie v7 für geordnete Szenarien wie Protokollierung und Sortierung
:::


## Beispiele

Beispiel: Eine UUID erzeugen

```sh
x uuid
```

Beispiel: Eine UUID erzeugen (verwendet zuerst den Systembefehl, fällt sonst auf pv4 zurück)

```sh
x uuid get
```

Beispiel: Eine UUIDv7 erzeugen (verwendet die System-UUID-Zufallsbits mit aktuellem v7-Zeitstempel)

```sh
x uuid v7
```

Beispiel: Eine UUIDv4 erzeugen (Systembefehl zuerst, sonst urandom)

```sh
x uuid v4
```

Beispiel: Millisekunden-Zeitstempel aus einer UUIDv7 ableiten

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x uuid get](/de/mod/uuid/get.md) | UUID erzeugen (verwendet zuerst den Systembefehl uuid/uuidgen, sonst pv4) |
| [x uuid v4](/de/mod/uuid/v4.md) | UUIDv4 erzeugen (verwendet zuerst den Systembefehl, sonst reine urandom-Erzeugung) |
| [x uuid pv4](/de/mod/uuid/pv4.md) | Reine UUIDv4-Erzeugung (verwendet /dev/urandom, ohne Abhängigkeit von uuid/uuidgen des Systems) |
| [x uuid v7](/de/mod/uuid/v7.md) | UUIDv7 erzeugen (zeitgeordnetes Format nach RFC 9562).

Bevorzugt die Zufallsquelle des System-UUID (/proc/sys/kernel/random/uuid oder uuid/uuidgen) zusammen mit einem aktuellen v7-Zeitstempel;

andernfalls wird auf die reine UUIDv7-Erzeugung (pv7) zurückgefallen. |
| [x uuid pv7](/de/mod/uuid/pv7.md) | Reine UUIDv7-Erzeugung (verwendet /dev/urandom, ohne Abhängigkeit von uuid/uuidgen des Systems) |
| [x uuid parsev7](/de/mod/uuid/parsev7.md) | Den codierten Unix-Zeitstempel in Millisekunden aus einem UUIDv7-String extrahieren |
