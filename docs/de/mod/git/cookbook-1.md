---
url: /de/mod/git/cookbook-1.md
---

# x git - Werkzeug zur Erweiterung von Git-Kommandos

Als Entwickler:in arbeitest du jeden Tag mit Git? `x git` legt eine Reihe praktischer Funktionen über das native Git und macht deinen Git-Workflow damit effizienter.

## Schnellstart

```sh
x git status          # Status ansehen
x git br              # Branches ansehen
x git lg              # Commit-Historie ansehen
```

## Erweiterungen für gängige Abläufe

Vergiss mühsame Git-Abläufe:

::::ul
:::li `x git undo`
Macht die letzte Operation rückgängig, egal ob Staging oder Commit — einfach zurückrollen
:::

:::li `x git recent`
Zeigt zuletzt benutzte Branches an, zum schnellen Wechseln
:::

:::li `x git clean`
Entfernt unversionierte Dateien, mit interaktiver Auswahl
:::
::::

## Interaktive Operationen

Interaktive Auswahl mit fzf:

```sh
x git add -p          # Interaktives Staging
x git br fz           # Interaktive Branch-Auswahl
x git checkout fz     # Interaktives Checkout
```

## Commit-Vorlagen

Commit-Nachrichten vereinheitlichen, beginnend mit Vorlagen:

```sh
x git commit          # Mit Vorlage committen
x git cm "fix: bug"   # Schneller Commit
```

## Erweiterte Logs

Die Commit-Historie intuitiver ansehen:

```sh
x git lg
```

## Alias-Übersicht

| Befehl | Beschreibung |
|--------|-------------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | Erweitertes Log |

::: tip
`x git` ist vollständig mit den nativen Git-Kommandos kompatibel. Du kannst frei zwischen den erweiterten Funktionen und den nativen Kommandos wählen.
:::
