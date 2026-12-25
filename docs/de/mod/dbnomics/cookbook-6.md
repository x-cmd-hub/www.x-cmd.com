---
url: /de/mod/dbnomics/cookbook-6.md
---

# Codex — Zinssätze der Notenbanken weltweit abfragen

"Hat Chinas Notenbank zuletzt die Zinsen gesenkt?" — um das zu beantworten, brauchst du historische Zinsdaten der Notenbank und musst prüfen, ob es zuletzt eine Absenkung gab. Früher hättest du die Website der Notenbank besuchen und die Verlautbarungen durchsuchen oder die Daten manuell auf der BIS-Website nachschlagen müssen.

Sag es einfach Codex, und `x dbnomics` gibt dir die Antwort direkt.

## Schnellstart

```bash
Nutze x dbnomics, um zu prüfen, ob Chinas Notenbank zuletzt die Zinsen gesenkt hat — ich muss die jüngsten Trends der Geldpolitik verstehen
```

Codex holt über den Alias `bis.rate.cn` historische Zinsdaten der chinesischen Notenbank und analysiert, ob es zuletzt Anpassungen gab. Gab es eine Senkung, markiert Codex Zeitpunkt und Höhe jeder Senkung; blieb der Zins unverändert, sagt es dir "in den vergangenen X Monaten unverändert".

## FAQ

### Q: Wie benutzt du die BIS-Aliase für Notenbankzinsen?

Das Format ist `bis.rate.<country code>`:

- `bis.rate.us` — Leitzins der Fed
- `bis.rate.cn` — Leitzins der PBOC
- `bis.rate.eu` — Leitzins der EZB
- `bis.rate.jp` — Leitzins der BoJ
- `bis.rate.gb` — Leitzins der Bank of England

Alle Notenbank-Codes nachschlagen: `x dbnomics code cbpol`

### Q: Welche konkreten Informationen liefert Codex?

Für die Frage "Hat die Notenbank die Zinsen gesenkt?" liefert Codex:
- **Zinsverlaufsdiagramm** — Zeitreihe der Notenbankzinsen der vergangenen 1-2 Jahre
- **Letzte Anpassung** — Zeitpunkt und Höhe (zum Beispiel "Zinssenkung um 10 Basispunkte im September 2024")
- **Aktuelles Zinsniveau** — letzter Wert
- **Trendurteil** — zum Beispiel "seit einem halben Jahr unverändert"

### Q: Kann ich mit anderen Notenbanken vergleichen?

Ja:
- "Nutze x dbnomics, um zu prüfen, ob die Fed zuletzt die Zinsen erhöht hat"
- "Nutze x dbnomics, um die Zinsentwicklung in den USA und in China über die letzten drei Jahre zu vergleichen"
- "Nutze x dbnomics, um zu sehen, wann die japanische Notenbank die Negativzinsen beendet hat"

Mit dem Befehl `align` vergleichst du die Zinssätze mehrerer Länder:
```bash
x dbnomics align bis.rate.us bis.rate.cn bis.rate.eu
```

### Q: Welche anderen Daten liefert das BIS?

Das BIS liefert auch Wechselkursdaten im Format `bis.<currency code>`:
- `bis.eur` — EUR/USD-Wechselkurs
- `bis.cny` — CNY/USD-Wechselkurs
- `bis.jpy` — JPY/USD-Wechselkurs

### Q: Wie oft werden die Zinsdaten aktualisiert?

Nach jeder Notenbanksitzung. Die Fed hat 8 FOMC-Sitzungen pro Jahr (etwa alle 6-8 Wochen), die EZB etwa 8-10, und die People's Bank of China etwa 10-12.
