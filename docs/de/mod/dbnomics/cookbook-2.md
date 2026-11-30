---
url: /de/mod/dbnomics/cookbook-2.md
---

# x dbnomics: Datenbeschaffung und Bereinigung in einem einzigen Befehl

Du willst herausfinden, ob die US-Inflation tatsächlich abkühlt und ob der Arbeitsmarkt schwächer wird. Du brauchst vier Datenpunkte: CPI, Arbeitslosenquote, offene Stellen und die Rendite der 10-jährigen Staatsanleihen.

Vier Datenpunkte, vier verschiedene Websites, vier verschiedene Formate. Manche sind monatlich, manche jährlich. Am Ende machst du VLOOKUP-Akrobatik in Excel, nur um alles auf dieselbe Zeitachse zu bringen. Allein die Datenaufbereitung kostet über eine halbe Stunde.

x dbnomics löst das mit einem einzigen Befehl `align`: Er holt alles auf einmal und richtet die Zeitachsen automatisch aus, wobei fehlende Werte über unterschiedliche Frequenzen hinweg gefüllt werden. Was früher 40 Minuten mühsamer Datenaufbereitung kostete, dauert jetzt 30 Sekunden.

## Schnellstart

```bash
# Einen einzelnen Indikator abfragen
x dbnomics data bls.cpi --csv

# Mehrere Indikatoren ausrichten
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# In eine Datei schreiben
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## FAQ

### Q: Was ist der Unterschied zwischen align und data?

`data` holt eine einzelne Reihe. `align` holt mehrere Reihen gleichzeitig und richtet die Zeitachsen automatisch aus: wenn die Datenquellen unterschiedliche Zeitraster haben (monatlich, quartalsweise, jährlich), vereinheitlicht der Server sie und füllt die fehlenden Werte. Für vergleichende Analysen nimm `align`.

### Q: Was, wenn die Daten von verschiedenen Websites unterschiedliche Frequenzen haben?

`align` erledigt das automatisch. Zum Beispiel ist BLS CPI monatlich, der Goldpreis von WB jährlich - nach dem Ausrichten ist alles auf Monat vereinheitlicht, und Monate ohne Jahresdaten werden mit null gefüllt.

### Q: Welche fertigen Aliase gibt es?

Inflation (`bls.cpi`, `imf.us.inflation`), Wachstum (`imf.cn.gdp.growth`), Beschäftigung (`bls.unemployment`, `bls.payrolls`), Zinssätze (`fed.10y`, `bis.rate.us`), Wechselkurse (`bis.eur`, `bis.cny`), Rohstoffe (`wb.gold`, `wb.oil`), Fiskal (`imf.us.gov.debt.gdp`). Führe `x dbnomics alias` für die vollständige Liste aus.

### Q: Kann ich das zeitgesteuert laufen lassen?

Ja. Setze den Befehl `align` in die crontab, damit er regelmäßig läuft, schreibe die Ergebnisse an einen festen Pfad und kombiniere das mit Excel- oder Python-Skripten, um Diagramme automatisch zu erzeugen.

### Q: Wie finde ich die Daten, die ich brauche?

`x dbnomics search "GDP"` für die Volltextsuche → `x dbnomics dataset ECB` zum Durchsuchen der Datensätze → `x dbnomics series ECB MIR`, um eine bestimmte Reihe anzusehen → sobald du eine nutzbare ID hast, packst du sie in dein Skript.
