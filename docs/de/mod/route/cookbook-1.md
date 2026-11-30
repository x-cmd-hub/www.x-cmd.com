---
url: /de/mod/route/cookbook-1.md
---

# x route - Routing-Tabelle ansehen

Der Befehl `x route` zeigt die Routing-Tabelle deines Systems an. Er stellt mehrere Ausgabeformate bereit, sodass du je nach Bedarf die passende Anzeigeform wählen kannst.

## Schnellstart

Der einfachste Weg ist, den Befehl `x route` direkt auszuführen:

```bash
x route
```

Damit wird die Routing-Tabelle im Standardformat angezeigt (in der Regel als Tabelle).

## Ausgabeformate

`x route` unterstützt mehrere Ausgabeformate, die über die folgenden Optionen gewählt werden können:

::::ul
:::li `-c` oder `--csv`
Gibt die Routing-Tabelle im CSV-Format (Comma Separated Values) aus. CSV eignet sich gut, um die Daten in Tabellenkalkulationsprogramme zu importieren und dort weiterzuverarbeiten und auszuwerten
```bash
x route --csv
```
:::

:::li `-t` oder `--tsv`
Gibt die Routing-Tabelle im TSV-Format (Tab Separated Values) aus. TSV funktioniert ähnlich wie CSV, verwendet aber Tabulatoren als Trennzeichen
```bash
x route --tsv
```
:::

:::li `-r` oder `--raw`
Gibt die Routing-Tabelle im Rohdatenformat aus. Dabei wird die ursprüngliche Datenstruktur der Routing-Tabelle angezeigt, praktisch für die programmatische Verarbeitung
```bash
x route --raw
```
:::
::::

## Beispiele

Einige Beispiele für `x route`-Befehle und ihre Ausgaben:

**Standardausgabe (Tabellenformat):**

```bash
x route
```

**(Beispielausgabe)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**CSV-Ausgabe:**

```bash
x route --csv
```

**(Beispielausgabe)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**Rohdatenausgabe:**

```bash
x route --raw
```

**(Beispielausgabe – das genaue Format hängt von der zugrunde liegenden Implementierung ab, hier nur zur Veranschaulichung)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## Hinweise

::: tip
- Dieser Befehl nutzt die Schnittstelle des Betriebssystems, über die die Routing-Tabelle ausgelesen wird.
- Der konkrete Inhalt der Ausgabeformate kann je nach Betriebssystem variieren.
:::
