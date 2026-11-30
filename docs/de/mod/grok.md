---
url: /de/mod/grok.md
---
# x grok

xAI-grok-Modell verwenden


::: tip
- xAI API Key abrufen: https://console.x.ai/team/default/api-keys
- In der interaktiven Umgebung kannst du `x grok init` zum Initialisieren der Konfiguration verwenden. Die Konfiguration wird lokal gespeichert.
- Mit dem Befehl `x grok --cfg apikey=<apikey>` kannst du einen Zugriffsschlüssel hinzufügen
- Dieses Modul befindet sich noch in der öffentlichen Testphase. Bei Problemen kannst du gerne ein Issue zur Rückmeldung einreichen.
:::


## Beispiele

Test der Verwendung des xAI-grok-Modells

```sh
@grok "What is the history of the Great Wall?"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x grok init](/de/mod/grok/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x grok --cfg](/de/mod/grok/--cfg.md) | Konfigurationselemente wie apikey und Modell verwalten |
| [x grok --cur](/de/mod/grok/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x grok model](/de/mod/grok/model.md) | Modelle anzeigen und verwalten |
