---
url: /de/mod/install/--run.md
---
# x install --run

Den Installationsbefehl ausführen, um Software zu installieren (standardmäßig interaktive Auswahl)

## Beispiele

Git-Installationsbefehl interaktiv auswählen und ausführen

```sh
x install git
```

jq automatisch mit brew installieren

```sh
x install --auto brew/jq
```

Beste Methode zur Installation von bun automatisch auswählen

```sh
x install --auto best/bun
```

## Verwendung

```sh
x install --run [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Software-Name oder Präfixformat wie brew/jq, sys/git, best/bun |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--auto` | Automatische Weiterleitung anhand des Präfixes (brew/*, apt/*, npm/*, sys/*, best/* usw.) |
