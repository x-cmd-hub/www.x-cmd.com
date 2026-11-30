---
url: /de/mod/arp/cookbook-1.md
---

# x arp - ARP-Cache-Tabelle ansehen

Das Modul `x arp` zeigt die ARP-Cache-Tabelle deines lokalen Systems an. Es unterstützt mehrere Ausgabeformate – interaktive TUI-Anwendungen, CSV und TSV –, sodass du die Daten der ARP-Tabelle auf unterschiedliche Weise ansehen und auswerten kannst.

## Schnellstart

Der einfachste Weg ist, den Befehl `x arp` direkt auszuführen:

```bash
x arp
```

::: tip
Dieser Befehl entspricht `x arp --auto`. Das System wählt den Ausgabemodus automatisch danach, ob stdout an ein Terminal (tty) gebunden ist: Ist das der Fall, startet die interaktive TUI-Anwendung (`--app`), andernfalls wird im TSV-Format (`--tsv`) ausgegeben.
:::

## Ausgabeformate

`x arp` bietet verschiedene Ausgabeformate für unterschiedliche Anforderungen:

:::: ul
::: li **`--app` (interaktives TUI)**
Zeigt die ARP-Tabelle im TUI, wenn stdout ein Terminal ist – praktisch zum Durchstöbern und Filtern; in diesem Fall ist es der Standard.
:::
::: li **`--tsv` / `-t`**
Gibt TSV aus, etwa für Tabellenkalkulationen oder Skripte. Kopfzeile: `ip, mac, if, suspicious, scope, type, vendor`.
:::
::: li **`--csv` / `-c`**
Wie TSV, aber kommagetrennt.
:::
::: li **`--raw` / `-r`**
Gibt die ARP-Daten im Rohformat aus.
:::
::::

## Erweiterte Optionen

Neben den grundlegenden Ausgabeformaten bietet `x arp` einige erweiterte Optionen:

:::: ul
::: li **`--all` / `-a`**
Listet jeden Eintrag auf, auch Zeilen mit `incomplete` MAC-Adressen (standardmäßig werden einige ausgeblendet).
:::
::: li **`--no-vendor` / `-n`**
Überspringt die Herstellerauflösung für eine ruhigere und schnellere Ausgabe.
:::
::::

## Beispiele

Einige Beispiele für `x arp`-Befehle:

:::: ul
::: li **ARP-Tabelle im interaktiven TUI-Modus ansehen**

```bash
x arp --app
```
:::
::: li **ARP-Tabelle im TSV-Format ausgeben**

```bash
x arp --tsv
```
:::
::: li **ARP-Tabelle im CSV-Format mit allen Einträgen ausgeben**

```bash
x arp --csv --all
```
:::
::: li **ARP-Tabelle im Rohformat ohne Herstellerinformationen ausgeben**

```bash
x arp --raw --no-vendor
```
:::
::::

## Mehr Infos

Besuche [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) für weitere Informationen.
