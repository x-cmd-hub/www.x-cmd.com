---
url: /de/mod/cron/match.md
---
# x cron match

Testen, ob eine Zeit einem Cron-Muster entspricht (standardmäßig aktuelle Zeit)


::: tip
Testen Sie Ihren Cron-Ausdruck mit match, bevor Sie ihn als Job hinzufügen
:::


## Verwendung

```sh
x cron match <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Cron-Zeitausdruck |
| `#2` | Zu testende Zeit (Format: min Stunde Tag Monat Wochentag), standardmäßig aktuelle Zeit |
