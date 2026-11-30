---
url: /de/mod/claw/cookbook-6.md
---

# WeChat Public Account automatisiert: Die KI übernimmt Themenrecherche und Veröffentlichung — 2 Stunden pro Tag gespart

Wenn du als Autor eines WeChat Public Account täglich veröffentlichen musst, bedeutet "ohne KI" Folgendes: mehrmals am Tag X, Reddit, GitHub, Weibo, Zhihu, Xiaohongshu und Bilibili durchsuchen, wertvolle Trends herausfiltern und über Winkel und Titel nachdenken. Das hat früher 2-3 Stunden gekostet und dir Zeit für echte Projekte und Produkterkundung weggenommen.

## Automatisierte Content-Pipeline

Mit x claw kannst du eine **automatisierte Content-Pipeline** bauen. Erstelle zum Beispiel in Feishu drei Bots und füge sie demselben Gruppenchat hinzu, jeder mit seinem eigenen Arbeitsbereich:

::::ul
:::li Topic-Bot (1 Agent, 3 Skills)
Die erste KI fängt die neuesten Trends von X, Reddit und GitHub ein und filtert sie nach Themen-Keywords (KI, neue Energie, Konsumgüter usw.)

- **Info-Crawl-Skill**: Die neuesten Trends von X, Reddit und GitHub einfangen
- **Topic-Filter-Skill**: Die TOP10-Themen erzeugen, denen es lohnt zu folgen, mit Ereignisbeschreibung, Kernwinkel und Empfehlungstitel
- **Quality-Audit-Skill**: Eine feste Methodik anwenden, um die Themen zu prüfen und nicht-originelle oder veraltete Winkel herauszufiltern

:::li Artikel-Generierungs-Bot
Die zweite KI arbeitet als "Redakteurin" und erzeugt aus der Themenliste und dem Schreibstil vollständige Artikelentwürfe

:::li Publish-Bot
Die dritte KI nutzt den Agent Browser, um sich automatisch auf der Plattform des WeChat Public Account anzumelden und die erzeugten Artikel als Entwürfe zu veröffentlichen
:::
:::

Das Endergebnis sind **veröffentlichungsfertige WeChat-Public-Account-Artikel**.

:::
::::

## Grundkonfiguration

x claw unterstützt mehrere IM-Plattformen. Für die Grundeinrichtung schau in [Feishu AI Agent](/de/mod/claw/2-cn.md).
