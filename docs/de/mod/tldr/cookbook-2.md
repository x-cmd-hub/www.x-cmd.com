---
url: /de/mod/tldr/cookbook-2.md
---

# TLDR im Zeitalter der KI

Heutzutage gibt es zahlreiche Lösungen, um Befehle mithilfe großer Sprachmodelle (LLMs) abzufragen und zu erzeugen.

Zum Beispiel können das [co-Modul `alias ,=co`](/de/mod/co.md) oder [`@gemini`](/de/mod/gemini.md) aus dem Hause x-cmd smarte Befehle erzeugen:

```bash
, erstelle ein GitLab-Repository
```

```bash
@gemini erstelle ein GitLab-Repository
```

## LLM-Halluzinationen vermeiden: Mit TLDR zuverlässig arbeiten

Für manche speziellen oder komplexen Befehle erzeugen LLMs möglicherweise falsche oder "erfundene" Befehle. In solchen Fällen kannst du dem LLM verbindliche TLDR-Inhalte als Zusatzwissen mitgeben und so die Genauigkeit der Ergebnisse verbessern.

```bash
x tldr gh-issue | @gemini -p "alle Issues mit dem Label beginner erstellen"
```

## Als Wissensbasis: Verwandte Befehle schnell filtern und verstehen

TLDR ist außerdem eine ausgezeichnete Wissensbasis für Befehle. Mit der Fuzzy-Suche kannst du verwandte Befehle schnell filtern und verstehen:

```bash
x tldr fz
```

## Fuzzy-Suche mit Suchmaschinen verbessern

Du kannst die Fuzzy-Suche außerdem mit Suchmaschinen kombinieren, um das Sucherlebnis weiter zu verbessern:

```bash
x tldr bing
```
