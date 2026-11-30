---
url: /de/mod/dbnomics/data.md
---
# x dbnomics data

Beobachtungen für eine einzelne Serie direkt abrufen


::: tip
Nur einzelne Serien werden unterstützt. Nutze align für mehrere Serien.
:::

::: tip
Ohne Format-Flag öffnen interaktive Terminals die csv app; Pipe oder Redirect liefert TSV.
:::

::: tip
Aliase: IDs ohne / matchen zuerst dynamische Muster, dann die Alias-Tabelle. Siehe x dbnomics --help
:::


## Beispiele

Chinas BIP-Wachstumsrate abrufen; im interaktiven Terminal öffnet sich die csv app, per Pipe wird TSV ausgegeben

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV-Format: US-BIP, geeignet für Datenbankimport, Tabellenkalkulation oder Skripte

```sh
x dbnomics data --csv imf.us.gdp
```

TSV-Format: Wachstumsrate des thailändischen BIP, geeignet zur Pipe-Verarbeitung mit awk/grep

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON-Format: BIP pro Kopf Indiens, vollständige API-Antwort zur programmatischen Nutzung

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] Arbeitslosenquote Südkoreas

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] Inflationsrate Japans

```sh
x dbnomics data imf.jp.inflation
```

[IMF] US-Kerninflation (ohne Lebensmittel und Energie)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] US-Produktionslücke

```sh
x dbnomics data imf.us.output.gap
```

[IMF] US-Staatsverschuldung (% BIP)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] Staatseinnahmen Japans (% BIP)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] Staatsausgaben Deutschlands (% BIP)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] Netto-Kreditaufnahme der US-Regierung (% BIP)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] US-Beschäftigung (in Millionen)

```sh
x dbnomics data imf.us.employment
```

[IMF] Bevölkerung Chinas (Millionen)

```sh
x dbnomics data imf.cn.population
```

[IMF] Nationale Sparquote Japans (% BIP)

```sh
x dbnomics data imf.jp.savings
```

[IMF] Investitionen Koreas (% BIP)

```sh
x dbnomics data imf.kr.investment
```

[IMF] Leistungsbilanz Deutschlands (% BIP)

```sh
x dbnomics data imf.de.ca
```

[IMF] Exportwachstum der USA

```sh
x dbnomics data imf.us.exports
```

[IMF] Importwachstum Chinas

```sh
x dbnomics data imf.cn.imports
```

[IMF] Warenexportwachstum der USA

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] BIP-Deflator der USA

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] Chinas Anteil am Welt-BIP (PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] Reales BIP pro Kopf der USA in PPP (2017 intl. $)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] Nettostaatsschulden der USA (% BIP)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] Haushaltssaldo der USA (% BIP)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] US-Kern-CPI-Indexstand

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] EUR/USD-Wechselkurs

```sh
x dbnomics data bis.eur
```

[BIS FX] CNY/USD-Wechselkurs

```sh
x dbnomics data bis.cny
```

[BIS Rate] US-Fed-Leitzins

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] EZB-Leitzins

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] Leitzins der Bank von Japan

```sh
x dbnomics data bis.rate.jp
```

[BLS] US-CPI (monatlich)

```sh
x dbnomics data bls.cpi
```

[BLS] US-Arbeitslosenquote (monatlich)

```sh
x dbnomics data bls.unemployment
```

[BLS] US-Nonfarm-Payrolls (monatlich)

```sh
x dbnomics data bls.payrolls
```

[FED] Rendite der 10-jährigen US-Staatsanleihe

```sh
x dbnomics data fed.10y
```

[FED] Rendite der 2-jährigen US-Staatsanleihe

```sh
x dbnomics data fed.2y
```

[WB] Goldpreis (jährlich)

```sh
x dbnomics data wb.gold
```

[WB] Rohölpreis (jährlich)

```sh
x dbnomics data wb.oil
```

[WB] Kupferpreis (jährlich)

```sh
x dbnomics data wb.copper
```

[Vollständige ID] BIP Koreas

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Verwendung

```sh
x dbnomics data [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Serien-ID oder Alias (nur einzelne Serie) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Ausgabe im CSV-Format |
| `--tsv` | Ausgabe im TSV-Format |
| `--json` | Ausgabe im JSON-Format |
| `--raw` | Rohdaten-JSON-Antwort der API |
| `--limit` | Anzahl der zurückzugebenden Beobachtungen |
| `--offset` | Anzahl der zu überspringenden Beobachtungen |
