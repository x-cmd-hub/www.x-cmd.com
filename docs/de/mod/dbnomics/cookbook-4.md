---
url: /de/mod/dbnomics/cookbook-4.md
---

# Codex - IMF-WEO-Daten für wissenschaftliche Arbeiten abrufen

Wirtschaftliche Arbeiten brauchen oft IMF-WEO-Daten für Diagramme. Früher hieß das: auf der IMF-Website nach Datensätzen suchen, ein Konto anlegen, CSV herunterladen und dann mit Python oder Excel Diagramme zeichnen. Allein das richtige Dataset zu finden konnte Stunden dauern.

Heute sagst du Codex einfach, was du brauchst, und `x dbnomics` erledigt das direkt.

## Schnellstart

```bash
Nutze x dbnomics, um die US-GDP-Wachstumsdaten aus IMF WEO zu finden - ich brauche ein Zeitreihendiagramm für eine Seminararbeit
```

Codex nutzt den Alias `imf.us.gdp`, um die US-GDP-Wachstumsdaten aus IMF WEO direkt zu finden, erzeugt ein Zeitreihendiagramm nach wissenschaftlichen Standards und schreibt eine CSV-Datei, die du für die weitere Analyse in Stata, R oder Python importieren kannst.

## FAQ

### Q: Wie nutze ich dynamische IMF-WEO-Aliase?

Das Format lautet `imf.<country code>.<indicator suffix>`:

- `imf.us.gdp` - US-BIP (USD)
- `imf.us.gdp.growth` - US-BIP-Wachstum (% Änderung)
- `imf.us.gdp.ppp` - US-BIP in Kaufkraftparität
- `imf.cn.gdp.growth` - BIP-Wachstum in China

Alle Indikatorsuffixe nachschlagen: `x dbnomics code weoseries`

Häufige Indikatorsuffixe:
- `gdp` - BIP (USD)
- `gdp.growth` - BIP-Wachstum (%)
- `cpi` - CPI
- `inflation` - Inflationsrate
- `unemployment` - Arbeitslosenquote

### Q: Erfüllt das erzeugte Diagramm wissenschaftliche Standards?

Ja. Die Diagramme enthalten Achsenbeschriftungen, Legenden und Quellenangaben. Sag Codex "für eine Seminararbeit" und es erzeugt nach wissenschaftlichen Standards. Einheitenangaben der IMF-WEO-Daten: persons (Millionen), us_dollars (Milliarden), pcent_change (Prozentänderung).

### Q: Welche Statistik-Software kann diese Daten importieren?

CSV-Dateien lassen sich direkt importieren in:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: direkt öffnen

### Q: Wie formuliere ich das Literaturzitat?

Vorgeschlagenes Zitatformat: "Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform." Von Codex erzeugte Datendateien enthalten die vollständigen Quellenangaben.

### Q: Was, wenn ich Daten für mehrere Länder für eine Panelanalyse brauche?

Sag Codex "Ich brauche BIP-Wachstumsdaten für China, Indien, Brasilien, Russland und Südafrika von 2000 bis 2023 für eine Panelregression" und Codex holt die Daten und gibt sie im Panelformat aus.
