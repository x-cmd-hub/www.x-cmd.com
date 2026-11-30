---
url: /de/mod/dbnomics/cookbook-5.md
---

# Codex — Die neuesten Wirtschaftsdaten verfolgen

Wirtschaftsdaten folgen einem festen Rhythmus — das BLS veröffentlicht die CPI zu Beginn jedes Monats, das IMF legt das WEO zweimal im Jahr vor, und die Notenbanken aktualisieren ihre Zinssätze nach jeder Sitzung. Doch die Institute haben unterschiedliche Termine, und du kannst sie dir unmöglich alle merken.

Lass Codex das mit `x dbnomics` für dich verfolgen.

## Schnellstart

```bash
Nutze x dbnomics, um zu prüfen, welche wichtigen Wirtschaftsdaten zuletzt veröffentlicht wurden — ich muss die neuesten makroökonomischen Entwicklungen verfolgen
```

Codex liefert eine Liste der zuletzt aktualisierten Datensätze, mit Datenquellenname, Veröffentlichungszeitpunkt und Abdeckungsbereich. Wurde gerade wichtige BIP-, CPI- oder Zinsdaten veröffentlicht, holt Codex sie direkt ab und nennt dir die entscheidenden Zahlen, zum Beispiel "Das BIP-Wachstum der USA lag im 3. Quartal 2024 bei 2,8 %".

## FAQ

### Q: Wie benutzt du den Befehl lastupdate?

```bash
x dbnomics lastupdate
```

Gibt eine Liste der zuletzt aktualisierten Datensätze zurück, inklusive Datenquellenname (Provider), Veröffentlichungszeitpunkt und Abdeckungsbereich.

### Q: Welche Datenquellen verfolgt Codex?

Standardmäßig verfolgt er die wichtigsten:
- **IMF WEO** — wird üblicherweise im April und im Oktober veröffentlicht
- **BLS** — Beschäftigungs- und Inflationsdaten der USA, veröffentlicht am ersten Freitag jedes Monats
- **FED** — Zinsentscheidungen, veröffentlicht nach jeder FOMC-Sitzung
- **World Bank** — Rohstoffpreise, wöchentlich aktualisiert
- **BIS** — Leitzinsen der Notenbanken weltweit, aktualisiert nach jeder Notenbanksitzung

Du kannst Codex auch anweisen, sich auf eine bestimmte Datenquelle zu konzentrieren, zum Beispiel "nutze x dbnomics nur, um die Updates des IMF zu verfolgen".

### Q: Wie werde ich benachrichtigt, wenn neue Daten veröffentlicht werden?

Gib Codex konkrete Regeln:
- "Nutze x dbnomics, um die CPI-Daten des BLS zu verfolgen, und benachrichtige mich nach jeder Veröffentlichung"
- "Sag mir sofort Bescheid, wenn das IMF WEO veröffentlicht wird"
- "Wenn die Ergebnisse der Fed-Sitzung vorliegen, nutze x dbnomics, um die Zinsänderungen zu analysieren"

### Q: Gibt es Verzögerungen bei der Datenaktualisierung?

Die DBnomics-Plattform synchronisiert die Updates innerhalb weniger Stunden nach der Veröffentlichung der Quelldaten. Wenn du sofort abfragst, siehst du eventuell "Daten noch nicht aktualisiert" — versuche es später noch einmal.

### Q: Kann ich nur bestimmte Länder verfolgen?

Ja. Sag Codex "nutze x dbnomics nur, um Datenveröffentlichungen für China und die USA zu verfolgen", und Updates aus anderen Ländern werden herausgefiltert.
