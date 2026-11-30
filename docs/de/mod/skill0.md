---
url: /de/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 ist eine besondere Klasse von Skills, die als Null-Skill konzipiert ist.

Sie bündelt Meta-Wissen aus verschiedenen Domänen, darunter Best Practices + Daten-/Verhaltenskonventionen (z. B. rule, score).

Wir reduzieren die Informationsdichte und treten dafür ein, dass das LLM je nach aktueller Umgebung mit Werkzeugen in Echtzeit aus erstklassiger Dokumentation, dem Netzwerk und der Skill-Community abruft (z. B. x rfc, x cve, x wkp, agent-browser), auf Basis des Verständnisses handelt und so die am besten geeignete personalisierte Skill-Sammlung + Gedächtnis bildet.


::: tip Allgemeine Skills liefern aktuelle Betriebsanleitungen, Daten, Wissen und Methodik (inhaltsreich, werden aber möglicherweise nicht laufend aktualisiert).
Skill0 bündelt Meta-Wissen aus verschiedenen Domänen (Best Practices + Daten-/Verhaltenskonventionen, z. B. rule, score), enthält weniger (so gewollt) und treten dafür ein, dass das LLM die passenden Werkzeuge nutzt (x wkp / x rfc / x cve, Browser, Suchmaschinen usw.), um aktuelles Wissen und die zur aktuellen Umgebung passenden Praktiken zu holen.
:::

::: tip Das LLM aktualisiert seine Trainingsdaten, seine Methodik und seine Denkkette laufend, aber Datenhalluzinationen haben keine Lösung — man kann nicht erwarten, dass es verlustfrei komprimiert. Community- und persönliche Skills können veraltet sein oder Sicherheitsprobleme aufweisen.
Die Idee: die ständige Aktualisierungsfähigkeit des LLM nutzen, um externe Skills zu lesen; einmal verstanden, anhand der aktuellen Umgebung mit Primärdaten + formaler Logik verifizieren und eine personalisierte Skill-Sammlung + Gedächtnis bilden.
:::


## Beispiele

Alle Sub-Skills auflisten.

```sh
x skill0 ls
```

TSV-Ausgabe zur Weiterverarbeitung.

```sh
x skill0 ls --tsv
```

ccal auf seinen SKILL.md-Pfad auflösen.

```sh
x skill0 which ccal
```

In bucket/slug-Form.

```sh
x skill0 which data/ccal
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x skill0 ls](/de/mod/skill0/ls.md) | skill0-Katalog auflisten. Tabelle auf TTY, TSV in der Pipe. |
| [x skill0 which](/de/mod/skill0/which.md) | Einen Sub-Skill-Namen in seinen absoluten Pfad auflösen. |
