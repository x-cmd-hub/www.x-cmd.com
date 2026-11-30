---
url: /de/mod/shodan/internetdb.md
---
# x shodan internetdb

Informationen zu einer bestimmten IP-Adresse in der Netzwerkdatenbank von Shodan nachschlagen

## Beispiele

Informationen über die öffentliche IP des aktuellen Hosts abrufen

```sh
x shodan idb
```

Informationen über 8.8.8.8 abrufen

```sh
x shodan idb 8.8.8.8
```

## Verwendung

```sh
x shodan internetdb|idb <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine IP angeben. Wird keine IP angegeben, verwendet das Programm automatisch `x shodan ip`, um die externe IP des aktuellen Hosts zu ermitteln und die Abfrage auszuführen. |
