---
url: /de/mod/dbnomics/cookbook-7.md
---

# Codex — Aus 43.000 Datensätzen eine Datengeschichte erzählen

"Erzähl mir eine Datengeschichte über den globalen Klimawandel" — gib Codex ein Thema, und es durchsucht 43.000 Datensätze, wählt die überzeugendsten Daten aus, baut eine Erzählung auf und erzeugt einen reich illustrierten Visualisierungsreport.

Früher hätte ein Datenanalyst dafür mehrere Tage gebraucht. Heute sagst du Codex einfach, was du brauchst, und `x dbnomics` erledigt den Rest.

## Schnellstart

```bash
Nutze x dbnomics, um eine Datengeschichte über das chinesische Wirtschaftswunder der letzten 40 Jahre zu erzählen — ich muss die wichtigsten Treiber des chinesischen Wirtschaftswachstums verstehen
```

Codex durchsucht selbstständig mehrdimensionale Daten wie BIP, Pro-Kopf-Einkommen, Handelsvolumen und den Fortschritt der Industrialisierung und wählt die aussagekräftigsten Indikatoren aus, um die Erzählung aufzubauen. Der Report enthält: Chinas BIP-Wachstumskurve, die Veränderung des Pro-Kopf-Einkommens, die Ausweitung des Handelsvolumens, den Industrialisierungsfortschritt der Schlüsselindustrien und eine analytische textliche Interpretation.

## FAQ

### Q: Wie benutzt du den Befehl search?

`x dbnomics search` führt eine Volltextsuche über 43.000 Datensätze durch:

```bash
x dbnomics search "climate change"
x dbnomics search "population aging"
x dbnomics search "income inequality"
```

Codex filtert anhand der Suchergebnisse die repräsentativsten Datenreihen heraus.

### Q: Wie baut Codex die Erzählung auf?

In der Regel folgt sie diesem Aufbau:

1. **Hintergrund einordnen** — setzt die Szene mit Makrodaten, zum Beispiel "Chinas BIP lag 1980 bei nur 191,1 Mrd. USD"
2. **Trend darstellen** — macht Veränderungen über Zeitreihen sichtbar, etwa BIP-Wachstumskurven und die Ausweitung des Handelsvolumens
3. **Vergleichende Analyse** — vergleicht mit anderen Ländern im selben Zeitraum, zum Beispiel "Chinas BIP-Wachstum lag weit über dem globalen Durchschnitt"
4. **Vertiefte Einblicke** — analysiert die wichtigsten Wachstumstreiber wie Industrialisierung und exportorientierte Urbanisierung

### Q: Kann ich den Erzählstil vorgeben?

Ja. Sag Codex, welchen Stil du möchtest:

- "Wissenschaftlicher Stil" — streng, datenintensiv
- "Populärwissenschaftlicher Stil" — einfache Sprache für allgemeine Leser
- "Journalistischer Stil" — Aufbau ähnlich wie ein Feature-Artikel

### Q: Kann ich eigene Perspektiven einbringen?

Ja. Sag Codex nach der Erstellung des Reports, was du ergänzen möchtest, zum Beispiel "nimm die Perspektive der chinesischen Fertigungswende mit auf", und Codex passt die Erzählung an, um deine Perspektive einzubauen.

### Q: Lässt sich der Report als PDF exportieren?

Ja. Nutze die Druckfunktion deines Browsers, um als PDF zu exportieren, oder bitte Codex um die Rohdatendatei, um sie mit anderen Werkzeugen weiterzuverarbeiten.
