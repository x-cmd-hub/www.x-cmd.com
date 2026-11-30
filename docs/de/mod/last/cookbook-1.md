---
url: /de/mod/last/cookbook-1.md
---

# x last - Anmelde- und Abmelde-Einträge sowie Systemneustarts ansehen

Der Befehl `x last` zeigt die letzten An- und Abmelde-Einträge von Benutzern sowie die Einträge zu Systemneustarts. Er unterstützt mehrere Ausgabeformate (JSON, CSV) und Ansichten (Baumansicht), sodass du An- und Abmeldeinformationen schnell ansehen und auswerten kannst.

## Schnellstart

Hier sind einige häufige Beispiele für den Befehl `x last`:

::::ul
:::li Letzte An- und Abmelde-Einträge ansehen
```bash
x last
```
:::

:::li Als CSV ansehen
```bash
x last --csv
```
:::

:::li Als JSON ansehen
```bash
x last --json
```
:::

:::li Systemneustarts ansehen
```bash
x last --reboot
```
:::

:::li Nach Neustart gruppieren, in Baumansicht anzeigen
```bash
x last --tree
```
:::
::::

## Ausgabeformate und Ansichten

Der Befehl `x last` unterstützt die folgenden Ausgabeformate und Ansichten:

::::ul
:::li Standardformat
Zeigt An- und Abmeldezeiten, Benutzernamen und weitere Informationen in einem gut lesbaren Tabellenformat an
:::

:::li JSON-Format (`--json`)
Gibt die Daten im JSON-Format aus, sodass Programme sie leicht verarbeiten und auswerten können
:::

:::li CSV-Format (`--csv`)
Gibt die Daten im CSV-Format aus, sodass sie sich leicht in Tabellenkalkulationsprogramme importieren lassen
:::

:::li Baumansicht (`--tree`)
Gruppiert die An- und Abmelde-Einträge nach Systemneustart und stellt sie in einer Baumstruktur dar, sodass die Anmeldeaktivitäten in jedem Neustartzyklus klar erkennbar sind
:::
::::

## Zusammen mit anderen Befehlen verwenden

Der Befehl `x last` lässt sich mit anderen `x-cmd`-Befehlen kombinieren. Beispielsweise kannst du ihn mit `x grep` kombinieren, um die Anmeldeeinträge bestimmter Benutzer herauszufiltern.

::: tip
Die Kombination mit `x grep` hilft dir, die Anmeldehistorie bestimmter Benutzer schnell zu finden
:::

## Weitere Informationen

Der Befehl `x last` bietet einen großen Funktionsumfang, mit dem du die Anmeldeaktivitäten auf deinem System besser verstehst. Weitere Informationen findest du unter [https://x-cmd.com](https://x-cmd.com).
