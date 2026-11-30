---
url: /de/mod/claw/cookbook-9.md
---

# Täglich Finanznachrichten automatisch abrufen, die KI gibt anhand meiner Positionen Investment-Tipps

Für professionelle Investoren ist Information Geld. Jeden Tag stehen sie vor riesigen Mengen an Finanznachrichten, Diskussionen in sozialen Medien und Research-Berichten - wie filtert man effizient wirklich wertvolle Informationen, statt im Rauschen zu ertrinken?

## Mein Engpass

Finanz-Websites, Weibo, Xueqiu und öffentliche WeChat-Konten manuell durchzugeen kostet viel Zeit und Energie und bringt wenig. Noch wichtiger: **Informationen ohne Bezug zu deinen Positionen sind wertlos**. Dieselbe positive Politiknachricht ist für mich mit einer großen Position in erneuerbaren Energien etwas völlig anderes als für ein leeres Portfolio.

Ich wollte einen Assistenten, der:

- die neuesten Finanznachrichten aus meinen gefolgten Medien in Echtzeit abfängt
- sie mit meinen Aktienpositionen und meinen Anlagegewohnheiten verbindet
- Stimmung und technische Indikatoren automatisch analysiert
- Investment-Empfehlungen erzeugt und in meine Feishu-Tabelle schiebt

## Meine Lösung

Mit der IM-Plattform-Anbindung und der AI-Agent-Ausführung von x claw habe ich einen **automatisierten Investment-Research-Assistenten** gebaut.

::::ul
:::li Datensammlung
Über geplante Aufgaben werden jeden Tag vor Handelsbeginn automatisch Finanz-Schlagzeilen von X, Reddit und Xueqiu abgerufen

:::li KI-Analyse
Die KI filtert Nachrichten, die zu meinen Positionen passen (erneuerbare Energien, Halbleiter, Konsum), und wirft irrelevanten Ballast weg

:::li Erstellung von Investment-Empfehlungen
Die KI kombiniert Stimmung und technische Muster und gibt abgestufte Empfehlungen: "Genauer ansehen / Beobachten / Vorerst ignorieren"

:::li Feishu-Archiv
Die Ergebnisse werden automatisch in die mehrdimensionale Tabelle in Feishu geschrieben, mit Aktienname, Ereignisbeschreibung, Stimmungswert und empfohlener Aktion
:::
:::

:::
:::
::::

## Kernkonfiguration

x claw unterstützt mehrere IM-Plattformen. Für die Grundeinrichtung schau dir bitte [Telegram Integration](/de/mod/claw/2-en.md) an.

### AI-Agent-Engine konfigurieren

```bash
x agent --cfg zero_harness=claude
```

### Geplante Abruf-Aufgabe einrichten
Nutze den System-Cron oder die Aufgabenplanung von x claw, um Abruf und Analyse jeden Tag um 9:00 Uhr vor Handelsbeginn auszulösen
