---
url: /de/mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Protokolle des Gateway-Dienstes anzeigen (nach Zeitleiste sortiert)


::: tip Die Protokolle enthalten die Nachrichtenverarbeitung und Heartbeat-Aufzeichnungen aller IM-Plattformen.
Standardmäßig werden die letzten 50 Protokolleinträge angezeigt, danach folgt die Protokollausgabe in Echtzeit.

Mehrzeilige Einträge werden unterstützt (z. B. Agent-Ausgabe).

`D|claw:`-Debug-Protokolle sind standardmäßig ausgeblendet; mit --debug werden sie angezeigt.

Heartbeat-Protokolle sind mit [HB] gekennzeichnet, um sie leicht zu erkennen.
:::


## Beispiele

Szenario: Die letzten 50 Log-Einträge in Echtzeit ansehen, um aktuelle Probleme bei der Nachrichtenverarbeitung oder dem Heartbeat zu diagnostizieren

```sh
x claw log
```

Szenario: Protokolle der letzten 30 Minuten ansehen

```sh
x claw log --since 30m
```

Szenario: Die letzten 100 Log-Einträge ansehen

```sh
x claw log --last 100
```

Szenario: Die vollständige historische Protokollausgabe ansehen

```sh
x claw log --all
```

Szenario: Die vollständigen Protokolle einschließlich der claw-Debug-Informationen ansehen

```sh
x claw log --debug
```

## Verwendung

```sh
x claw log [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--since` |  | Protokolle seit der angegebenen Zeit anzeigen |
| `--last` |  | Nur die letzten N Log-Einträge der obersten Ebene anzeigen |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Vollständige Historie ausgeben (standardmäßig werden die letzten 50 Einträge angezeigt) |
| `--debug` | Debug-Protokolle des claw-Moduls anzeigen (standardmäßig ausgeblendet) |
