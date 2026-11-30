---
url: /de/mod/dbnomics/align.md
---
# x dbnomics align

Mehrere Reihen an einer einheitlichen Zeitachse ausrichten


::: tip
Ohne Format-Flag öffnen interaktive Terminals die csv app; bei Pipe oder Umleitung wird TSV ausgegeben.
:::

::: tip
Intern wird die JSON-API (align_periods=1) für echtes Alignment verwendet, fehlende Werte werden mit null aufgefüllt.
:::

::: tip
Richten Sie Serien desselben Anbieters mit gleicher Frequenz gemeinsam aus, um übermäßig viele null-Werte zu vermeiden.
:::

::: tip
Methoden zum Nachschlagen von Alias und vollständiger ID siehe x dbnomics --help
:::


## Beispiele

CPI USA/Deutschland/Japan vergleichen; im interaktiven Terminal öffnet sich csv app, per Pipe TSV

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV-Format: BIP USA/China vergleichen, geeignet für Datenbankimport, Tabellenkalkulation oder Skripte

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV-Format: US-Zinskurve vergleichen, geeignet zur Verarbeitung mit awk/grep in Pipelines

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON-Format: CPI USA/China/Deutschland vergleichen, vollständige API-Antwort für programmatische Nutzung

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

US-CPI vs. PPI vergleichen (BLS monatlich)

```sh
x dbnomics align bls.cpi bls.ppi
```

BIP-Wachstum China/Deutschland/Japan vergleichen (IMF jährlich)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

BIP-Wachstum China/Indien/Vietnam vergleichen (aufstrebendes Asien)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

Staatseinnahmen und -ausgaben der USA vergleichen (% BIP)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Staatsschulden USA/Japan/Deutschland vergleichen (% BIP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

PPP-BIP USA/China/Indien vergleichen

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

BIP pro Kopf (PPP) USA/Singapur/Korea vergleichen

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Leitzinsen von Fed/ECB/BOJ vergleichen

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

Arbeitslosenquote USA/Deutschland/Frankreich vergleichen

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

Nationale Sparquote USA/Japan/Deutschland vergleichen (% BIP)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

Kerninflation USA/Deutschland vergleichen

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

Leistungsbilanz USA/Deutschland/Japan vergleichen (% BIP)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

US/China/Indien-Anteil an Welt-BIP vergleichen (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

US-Brutto vs. Netto-Staatsverschuldung vergleichen (% BIP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

US-Warenexport- vs Importwachstum vergleichen

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

EUR/CNY/JPY-Wechselkursverläufe vergleichen

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

Gold-/Öl-/Kupferpreisverläufe vergleichen

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

EU-/US-/ASEAN-BIP-Wachstum vergleichen

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

Inflation in entwickelten vs. Schwellenländern vergleichen

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

EU-/US-/Euroarea-Arbeitslosigkeit vergleichen

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

Phillips-Kurve: US-Inflation vs. Arbeitslosigkeit

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

Okuns Gesetz: US-BIP-Wachstum vs. Arbeitslosigkeit

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

BRICS-Wachstum: BIP-Wachstum in China/Brasilien/Indien/Russland

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

Beveridge-Kurve: US-Arbeitslosigkeit vs. offene Stellen

```sh
x dbnomics align bls.unemployment bls.jolts
```

Fiskalische Nachhaltigkeit: US-Schulden, Einnahmen, Ausgaben (% BIP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Staatsverschuldung: Staatsverschuldung von Italien/Griechenland/Spanien/Deutschland (% BIP)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

S-I-Bilanz: US-Ersparnis vs. Investitionen (% BIP)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

Handelsdynamik: US-Export- vs. Importwachstum

```sh
x dbnomics align imf.us.exports imf.us.imports
```

Exportwettbewerbsfähigkeit: Exportwachstum in Deutschland/China/Japan

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

Investitionsgetriebenes Wachstum: BIP-Wachstum vs. Investitionsquote in Korea

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

Termprämie: Spread zwischen US-10Y- und 30Y-Treasuries

```sh
x dbnomics align fed.10y fed.30y
```

Globale Wirtschaftsstruktur: Welt-BIP-Anteil von China/USA/EU/Japan (IWF PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

Transatlantischer Arbeitsmarkt: Arbeitslosigkeit in USA/UK/Frankreich

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

Globale Ungleichgewichte: Leistungsbilanzsaldo von USA/China/Deutschland/Japan

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

Edelmetalle: Gold- vs. Silberpreisverlauf

```sh
x dbnomics align wb.gold wb.silver
```

Rohstoffzyklus: Öl- vs. Kupferpreise (Konjunkturbarometer)

```sh
x dbnomics align wb.oil wb.copper
```

USA vs. Welt: US vs. globales BIP-Wachstum

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

Inflation in Schwellenländern: Lateinamerika/Naher Osten/Afrika

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

Ausgabenansatz-BIP: Konsum/Investitionen/Exporte/Importe Deutschlands in CSV für Tabellenkalkulation (Eurostat jährlich)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

Produktionsansatz-BIP: Brutto-wertschöpfung Deutschlands nach Wirtschaftszweig in CSV für Tabellenkalkulation (Landwirtschaft/Industrie/Bau/Dienstleistungen, Eurostat jährlich)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

Ausgabenansatz-BIP: US-BIP und Konsum in CSV für Tabellenkalkulation (OECD jährlich, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

Ausgabenansatz-BIP: China-BIP und Konsum in CSV für Tabellenkalkulation (OECD jährlich, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

Ausgabenansatz-BIP: Konsum/Investitionen/Exporte/Importe Chinas in % des BIP als CSV (UNCTAD jährlich)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

Ausgabenansatz-BIP: Konsum/Investitionen/Exporte/Importe Japans in % des BIP als CSV (UNCTAD jährlich)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

Ausgabenansatz-BIP: Konsum/Investitionen/Exporte/Importe Europas in % des BIP als CSV (UNCTAD jährlich)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

Ausgabenansatz-BIP: Konsum/Investitionen/Exporte/Importe der USA in % des BIP als CSV (UNCTAD jährlich)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

Produktionsansatz-BIP: Bergbau/Dienstleistungen/Landwirtschaft/Sonstige Chinas in % des BIP als CSV (UNCTAD jährlich, Summe=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

Produktionsansatz-BIP: Verarbeitendes Gewerbe/Dienstleistungen/Landwirtschaft/Sonstige Frankreichs in % des BIP als CSV (UNCTAD jährlich, Summe=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

Produktionsansatz-BIP: Verarbeitendes Gewerbe/Dienstleistungen/Landwirtschaft/Sonstige der USA in % des BIP als CSV (UNCTAD jährlich, Summe=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

Produktionsansatz-BIP: Verarbeitendes Gewerbe/Dienstleistungen/Landwirtschaft/Sonstige Japans in % des BIP als CSV (UNCTAD jährlich, Summe=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

Produktionsansatz-BIP: Verarbeitendes Gewerbe/Dienstleistungen/Landwirtschaft/Sonstige Deutschlands in % des BIP als CSV (UNCTAD jährlich, Summe=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Verwendung

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erste Serien-ID oder Alias |
| `#2` | Zweite Serien-ID oder Alias |
| `#n` | Weitere Serien-IDs oder -Aliasse (gleicher Anbieter und gleiche Frequenz empfohlen) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Ausgabe im CSV-Format (Standard) |
| `--tsv` | Ausgabe im TSV-Format |
| `--json` | Ausgabe im JSON-Format |
| `--raw` | Rohe API-JSON-Antwort |
| `--limit` | Anzahl der zurückzugebenden Beobachtungen |
| `--offset` | Anzahl der zu überspringenden Beobachtungen |
