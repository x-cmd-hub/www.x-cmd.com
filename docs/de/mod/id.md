---
url: /de/mod/id.md
---
# x id

Verbessertes `id`-Kommando mit farbig strukturierter Ausgabe.

Zeigt UID, GID und Gruppenmitgliedschaften in lesbarer Form an.

Die Ausgabe ist strukturiert, um eine einfache Anzeige und das Filtern mit grep zu erleichtern.



Erkennt TTY automatisch und deaktiviert die Farben, wenn die Ausgabe weitergeleitet wird.

Fällt bei unbekannten Optionen auf das native `id`-Kommando zurück.


::: tip Ausgabefelder:
- uid: Benutzer-ID und Name
- gid: Primäre Gruppen-ID und Name
- groups: Alle zusätzlichen Gruppen
:::


## Beispiele

UID, GID und Gruppen des aktuellen Benutzers anzeigen (farbig)

```sh
x id
```

Identität eines bestimmten Benutzers anzeigen

```sh
x id root
```

Das native id-Kommando mit Argumenten ausführen

```sh
x id --exec -u
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x id cat](/de/mod/id/cat.md) | Benutzeridentität formatiert anzeigen (Standard) |
| [x id uid](/de/mod/id/uid.md) | Nur numerische UID anzeigen |
| [x id uid_](/de/mod/id/uid_.md) | UID-Ergebnis in der Variablen x_ ausgeben |
| [x id gid](/de/mod/id/gid.md) | Nur numerische GID anzeigen |
| [x id gid_](/de/mod/id/gid_.md) | GID-Ergebnis in der Variablen x_ ausgeben |
