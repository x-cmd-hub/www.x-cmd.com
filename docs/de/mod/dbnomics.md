---
url: /de/mod/dbnomics.md
---
# x dbnomics

DBnomics ist einer der weltweit größten Wirtschaftsdaten-Aggregatoren und bündelt kostenlose Daten von IMF, Weltbank, ECB und mehr.

Dieses Modul ist ein schlanker CLI-Wrapper von x-cmd für die DBnomics Web API (v22).


::: tip Keine Authentifizierung erforderlich. Alle API-Anfragen werden über x ccmd 1 Stunde zwischengespeichert.
Dokumentation: https://api.db.nomics.world/v22
:::

::: tip Empfohlener Erkundungsweg:
1. x dbnomics alias — vordefinierte Aliase ansehen (us.cpi, bis.eur usw.)
2. x dbnomics search &lt;keyword&gt; — Volltextsuche in Datensätzen
3. x dbnomics provider — Datenanbieter durchsuchen
4. x dbnomics dataset &lt;provider&gt; — bestimmte Datensätze durchsuchen
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — Serien auflisten
:::

::: tip So finden Sie eine vollständige Serien-ID:
1. x dbnomics provider — provider_code finden (z.B. IMF, BIS)
2. x dbnomics dataset &lt;provider&gt; — dataset_code finden (z.B. WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — series_code finden

Format der vollständigen ID: provider_code/dataset_code/series_code
:::

::: tip
Der data-Unterbefehl unterstützt nur einzelne Serien. Verwenden Sie align für die Ausrichtung mehrerer Serien.
:::

::: tip Hinweise zu IMF-WEO-Einheiten: persons = Millionen, us_dollars = Milliarden, pcent_change = prozentuale Veränderung.
Die DBnomics-API liefert keine Größenordnungsangaben; beziehen Sie sich auf die offizielle Dokumentation der jeweiligen Datenquelle.
:::

::: tip Dynamischer IMF-WEO-Alias — imf.&lt;cc&gt;.&lt;suffix&gt;
Beispiele: imf.th.gdp (BIP Thailand), imf.kr.cpi (CPI Korea), imf.cn.gdp.growth (BIP-Wachstum China)

Ländercodes: x dbnomics code region2

Indikatorsuffixe: x dbnomics code weoseries
:::

::: tip Dynamischer Alias für IMF-WEO-Wirtschaftsgruppen — imf.&lt;group&gt;.&lt;suffix&gt;
Beispiele: imf.eu.gdp (BIP der EU), imf.g7.gdp.growth (G7-Wachstum), imf.asean.ppp (ASEAN PPP)

Gruppen: eu (EU), euro (Euroraum), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

Vollständige Liste: x dbnomics code weoagg
:::

::: tip Dynamischer Alias für BIS-Wechselkurse — bis.&lt;currency&gt; (monatlich gegen USD)
Beispiele: bis.eur (Euro), bis.cny (CNY), bis.jpy (JPY)

Währungscodes: x dbnomics code currency
:::

::: tip Dynamischer Alias für BIS-Leitzinsen — bis.rate.&lt;cc&gt; (monatlicher Leitzins)
Beispiele: bis.rate.us (Fed), bis.rate.eu (ECB), bis.rate.jp (BOJ)

Ländercodes: x dbnomics code cbpol
:::

::: tip Vordefinierte Aliase (bls.cpi, fed.10y, wb.gold usw.) werden von x dbnomics alias verwaltet.
IDs ohne / werden zuerst gegen dynamische Muster, dann gegen die vordefinierte Alias-Tabelle geprüft.
:::

::: tip gov.*-Indikatoren unterscheiden absolute Werte von Verhältnissen: gov.revenue ist in Landeswährung, gov.revenue.gdp ist % des BIP.
ppp.share ist der Anteil des Landes am weltweiten BIP (auf PPP-Basis).
:::


## Beispiele

Chinas BIP-Wachstumsrate abrufen (IMF WEO jährlich)

```sh
x dbnomics data imf.cn.gdp.growth
```

US-BIP auf Kaufkraftparität abrufen

```sh
x dbnomics data imf.us.ppp
```

US-Staatsverschuldung abrufen (% BIP)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

US-Staatseinnahmen abrufen (% BIP)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

US-Kerninflation abrufen (ohne Lebensmittel und Energie)

```sh
x dbnomics data imf.us.core.inflation
```

US-Outputlücke abrufen (% des potenziellen BIP)

```sh
x dbnomics data imf.us.output.gap
```

Beschäftigung in Japan abrufen (Millionen)

```sh
x dbnomics data imf.jp.employment
```

Südkoreanische Nationalersparnis abrufen (% BIP)

```sh
x dbnomics data imf.kr.savings
```

Leistungsbilanzsaldo Deutschlands abrufen (% BIP)

```sh
x dbnomics data imf.de.ca
```

Chinas Anteil am weltweiten BIP abrufen (PPP-Basis)

```sh
x dbnomics data imf.cn.ppp.share
```

US-BIP-Deflator abrufen

```sh
x dbnomics data imf.us.gdp.deflator
```

Nettoverschuldung Japans abrufen (% BIP)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

BIP-Wachstumsrate der EU abrufen

```sh
x dbnomics data imf.eu.gdp.growth
```

Inflationsrate der G7 abrufen

```sh
x dbnomics data imf.g7.inflation
```

US-CPI abrufen (BLS monatlich)

```sh
x dbnomics data bls.cpi
```

EUR/USD-Wechselkurs abrufen

```sh
x dbnomics data bis.eur
```

Fed-Leitzins abrufen

```sh
x dbnomics data bis.rate.us
```

Goldpreis abrufen (WB jährlich)

```sh
x dbnomics data wb.gold
```

CPI von USA/Deutschland/Japan vergleichen (IMF WEO jährlich)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

US-Fiskaleinnahmen, -ausgaben und Nettokreditvergabe vergleichen (% BIP)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

US-Renditekurve vergleichen

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

PPP-BIP von China/USA/Japan vergleichen (Kaufkraftparität)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

Alle vordefinierten Aliase auflisten

```sh
x dbnomics alias
```

Alle IMF-WEO-Indikatorsuffixe auflisten

```sh
x dbnomics code weoseries
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dbnomics provider](/de/mod/dbnomics/provider.md) | Datenanbieter abfragen |
| [x dbnomics dataset](/de/mod/dbnomics/dataset.md) | Datensätze abfragen |
| [x dbnomics series](/de/mod/dbnomics/series.md) | Zeitreihen abfragen |
| [x dbnomics search](/de/mod/dbnomics/search.md) | Volltextsuche in Datensätzen |
| [x dbnomics lastupdate](/de/mod/dbnomics/lastupdate.md) | Kürzlich aktualisierte Datensätze und Anbieter auflisten |
| [x dbnomics index](/de/mod/dbnomics/index.md) | Lokalen Datensatzindex erzeugen und abfragen |
| [x dbnomics alias](/de/mod/dbnomics/alias.md) | Vordefinierte Alias-Tabelle für Indikatoren ansehen |
| [x dbnomics data](/de/mod/dbnomics/data.md) | Beobachtungen für eine einzelne Serie direkt abrufen |
| [x dbnomics align](/de/mod/dbnomics/align.md) | Mehrere Reihen an einer einheitlichen Zeitachse ausrichten |
| [x dbnomics code](/de/mod/dbnomics/code.md) | Code-Referenztabellen zum Erstellen dynamischer Aliase ansehen. Details: x dbnomics code --help |
