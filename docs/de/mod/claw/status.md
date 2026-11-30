---
url: /de/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Status des Gateway-Dienstes anzeigen


::: tip Standardmäßig wird ein benutzerfreundliches Blockformat mit Overview / Heartbeat / IM Connections / Cron Jobs ausgegeben.
Verwenden Sie `x claw status --yaml` für eine maschinenlesbare Ausgabe.
:::


## Beispiele

Szenario: Schnell prüfen, ob das Gateway läuft, sowie IM-Verbindungen und Agentenstatus ansehen

```sh
x claw status
```

Szenario: YAML zur Auswertung durch Skripte ausgeben

```sh
x claw status --yaml
```

## Verwendung

```sh
x claw status [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yaml` | Maschinenlesbares YAML ausgeben (entspricht dem bisherigen Verhalten von x claw status) |
