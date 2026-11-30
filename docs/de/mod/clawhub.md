---
url: /de/mod/clawhub.md
---
# x clawhub

ClawHub ist der von dem OpenClaw-Team bereitgestellte Skill-Marktplatz mit einer kuratierten Sammlung hochwertiger Skill-Pakete.

Das clawhub-Modul ist ein schlanker CLI-Wrapper von x-cmd für die ClawHub-Plattform-API, mit dem Sie Skill-Pakete suchen, anzeigen, herunterladen, veröffentlichen und verwalten können.


::: tip Nutzer in China werden standardmäßig über eine von der Huoshang Engine betriebene Spiegel-Website (cn.clawhub-mirror.com) beschleunigt.
Der Spiegel kann Synchronisierungsverzögerungen aufweisen — neu veröffentlichte Skills könnten vorübergehend nicht verfügbar sein.

Um zur Hauptseite zurückzuwechseln, führen Sie `x clawhub --cfg endpoint="https://clawhub.ai"` aus.
:::

::: tip
Führen Sie zuerst `x clawhub login` aus, um Funktionen zu nutzen, die eine Authentifizierung erfordern, wie das Veröffentlichen
:::

::: tip
ClawHub-API - https://clawhub.ai/api/v1/openapi.json
:::


## Beispiele

Neueste Skills durchsuchen

```sh
x clawhub explore
```

Top 10 der trendenden Skills anzeigen

```sh
x clawhub explore --sort trending --limit 10
```

Nach Skills suchen, die http enthalten

```sh
x clawhub search "http"
```

Skill-Details anzeigen

```sh
x clawhub skill get ontology
```

Skill-Paket in eine Datei herunterladen

```sh
x clawhub download ontology -o ./ontology.zip
```

Mit Token anmelden

```sh
x clawhub login clh_xxxx
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x clawhub --cfg](/de/mod/clawhub/--cfg.md) | Konfigurationselemente verwalten (anzeigen/setzen/löschen) |
| [x clawhub --cur](/de/mod/clawhub/--cur.md) | Aktuell wirksame Konfigurationswerte anzeigen |
| [x clawhub login](/de/mod/clawhub/login.md) | ClawHub-Konto anmelden |
| [x clawhub logout](/de/mod/clawhub/logout.md) | Vom ClawHub-Konto abmelden |
| [x clawhub whoami](/de/mod/clawhub/whoami.md) | Informationen zum aktuell angemeldeten Konto anzeigen |
| [x clawhub account](/de/mod/clawhub/account.md) | Kontoverwaltung (whoami/login/logout) |
| [x clawhub explore](/de/mod/clawhub/explore.md) | Neueste Skills durchsuchen |
| [x clawhub search](/de/mod/clawhub/search.md) | ClawHub-Skill-Marktplatz durchsuchen |
| [x clawhub skill](/de/mod/clawhub/skill.md) | Skill-Verwaltung (suchen/abrufen/veröffentlichen/löschen/übertragen) |
| [x clawhub download](/de/mod/clawhub/download.md) | Ein Skill-Paket herunterladen |
| [x clawhub check](/de/mod/clawhub/check.md) | Lokales Skill-Verzeichnis auf Probleme vor der Veröffentlichung prüfen |
| [x clawhub preview](/de/mod/clawhub/preview.md) | Vorschau der Skill-Veröffentlichung in /tmp erstellen |
| [x clawhub publish](/de/mod/clawhub/publish.md) | Vollständiger Veröffentlichungsablauf (check -&gt; preview -&gt; upload) |
