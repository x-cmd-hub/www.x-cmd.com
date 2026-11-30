---
url: /de/mod/bwh/info.md
---
# x bwh info

Anzeigen detaillierter Informationen über Ihre VPS.

## Beispiele

VPS-Informationen abrufen und im Terminal ausgeben

```sh
x bwh info get
```

Informationen über laufende VPS anzeigen

```sh
x bwh info live
```

Informationen über das aktuell verwendete und optional installierte VPS-System abrufen

```sh
x bwh info availableos
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | VPS-Informationen abrufen |
| [x bwh info live](#x-bwh-info-live) | Informationen über laufende VPS anzeigen |
| [x bwh info availableos](#x-bwh-info-availableos) | Informationen über installierte und verfügbare VPS-Systeme abrufen |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Gibt ein Array mit dem detaillierten Audit-Protokoll zurück, das unter Audit Log in KiwiVM angezeigt wird. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | Wenn Sie in kurzer Zeit zu viele API-Aufrufe durchführen, beginnt die KiwiVM-API möglicherweise für einige Minuten, Ihre Anfragen verwerfen. Mit diesem Aufruf können Sie dies überwachen. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Gibt ein zweidimensionales Array mit den detaillierten Nutzungsstatistiken zurück, die unter Detailed Statistics in KiwiVM angezeigt werden. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Informationen zu Dienstsperren abrufen. |
| [x bwh info brief](#x-bwh-info-brief) | kurzer Bericht zum Datenverbrauch und zum nächsten Zurücksetzungszeitpunkt |


### x bwh info get

VPS-Informationen abrufen


- **Verwendung**:

```sh
x bwh info get
```

### x bwh info live

Informationen über laufende VPS anzeigen


- **Verwendung**:

```sh
x bwh info live
```

### x bwh info availableos

Informationen über installierte und verfügbare VPS-Systeme abrufen


- **Verwendung**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Gibt ein Array mit dem detaillierten Audit-Protokoll zurück, das unter Audit Log in KiwiVM angezeigt wird.


- **Verwendung**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

Wenn Sie in kurzer Zeit zu viele API-Aufrufe durchführen, beginnt die KiwiVM-API möglicherweise für einige Minuten, Ihre Anfragen verwerfen. Mit diesem Aufruf können Sie dies überwachen.


- **Verwendung**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Gibt ein zweidimensionales Array mit den detaillierten Nutzungsstatistiken zurück, die unter Detailed Statistics in KiwiVM angezeigt werden.


- **Verwendung**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Informationen zu Dienstsperren abrufen.


- **Verwendung**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

kurzer Bericht zum Datenverbrauch und zum nächsten Zurücksetzungszeitpunkt


- **Verwendung**:

```sh
x bwh info brief
```