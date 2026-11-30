---
url: /de/mod/dbnomics/cookbook-3.md
---

# Kein API-Key nötig - Ein Befehl für ein wirtschaftliches Gehirn im Agenten

Du gibst deinem Agenten Wirtschaftsdaten-Analyse hinzu. Er muss Fragen beantworten können wie "Was hätte ein Fed-Zinssenkung um 50 bp für die Währungen der Schwellenländer?"

Du brauchst eine Wirtschaftsdatenquelle. Ein paar gängige Optionen:

- **Bloomberg API**: Startet bei 20.000 $ pro Jahr. Die umfassendsten Daten, aber für kleine Teams unerreichbar.
- **FRED API**: Kostenlos, aber du musst ein Formular ausfüllen und Tage auf die Freigabe des Keys warten. Die Daten sind überwiegend auf die USA ausgerichtet.
- **Selbst scrapen von IMF-/BIS-/ECB-Websites**: Jede Plattform hat andere Formate. Parsen, Bereinigen und Ausrichten der Zeitachsen - das schreibst du alles selbst.

Keine davon ist ideal. Zu teuer, zu langsam oder zu viel Glue-Code.

## DBnomics

x dbnomics geht einen anderen Weg. DBnomics ist selbst eine offene Plattform zur Datenaggregation - keine Bezahlschranken, keine Registrierung, kein API-Key. 96 Datenplattformen und 43.000 Datensätze sind frei zugänglich. x dbnomics legt eine CLI darum und presst die Arbeit des Datensuchens, des Datensammelns und des Ausrichtens der Zeitachsen in einen einzigen Befehl.

Für Entwickler heißt das dreierlei.

### Keine Authentifizierung zu verwalten

Keine API-Keys zu beantragen, keine Tokens zu erneuern, keine Registrierungsformulare auszufüllen. Wenn dein Agent eine Shell starten kann, bekommt er auch Daten.

### Keinen Glue-Code zu schreiben

Die Ausgabe kommt direkt als CSV oder JSON - du musst nicht das eigene Antwortformat jeder Plattform parsen. Mehrere Reihen mit unterschiedlichen Zeitachsen? `align` richtet sie automatisch aus und füllt die Lücken mit null. Eigene Merge-Logik ist nicht nötig.

### Agenten können Daten selbst erkunden

Gib deinem Agenten Zugriff auf `x dbnomics search` und `x dbnomics index ls`, dann kann er Datensätze durchsuchen, Indikatoren finden und Ergebnisse selbst abrufen. Du musst nicht jeden verfügbaren Indikator vorab aufzählen.

Bloomberg ist zu teuer, FRED ist zu langsam, selbst Scrapen zu mühsam. x dbnomics füllt genau diese Lücke - eine Wirtschaftsdatenschicht, für die du keinen Key brauchst.

---

## FAQ

### Q: Kostenlos - ist die Datenqualität verlässlich?

Die Daten stammen von offiziellen Institutionen wie IMF, BIS, ECB und World Bank. DBnomics ist eine der größten offenen Plattformen zur Aggregation von Wirtschaftsdaten weltweit und wird in Wissenschaft und Finanzwesen breit genutzt. x dbnomics standardisiert und cached nur - die Originaldaten werden nicht verändert.

### Q: Wie oft werden die Daten aktualisiert?

Das hängt von der jeweiligen Originalquelle ab. Monatliche Indikatoren (CPI, Beschäftigung) werden üblicherweise 1-2 Tage nach der Veröffentlichung aktualisiert. Jährliche Indikatoren aktualisieren sich im Rhythmus ihres Veröffentlichungszyklus. Mit `x dbnomics lastupdate` prüfst du das letzte Update.

### Q: Wie unterscheidet sich das von der direkten Nutzung der DBnomics REST API?

x dbnomics legt drei Ebenen über die API:

1. Alias-System - `bls.cpi` statt `BLS/cu/CUSR0000SA0`, damit Agenten es leichter verstehen und sich merken;
2. der Befehl `align` richtet die Zeitachsen mehrerer Reihen automatisch aus, eigene Merge-Logik ist nicht nötig;
3. eingebauter 1-Stunden-Cache, damit identische Anfragen nicht immer wieder die ferne API treffen.

### Q: Wie bringe ich dem Agenten bei, welche Daten verfügbar sind?

Einfacher Ansatz: Schreibe die Ausgabe von `x dbnomics alias` in den System-Prompt - der Agent sieht die vollständige Alias-Liste und weiß, was er abfragen kann. Fortgeschrittener Ansatz: Gib dem Agenten Zugriff auf `x dbnomics search` und `x dbnomics index ls`, damit er bei Bedarf selbst erkundet.
