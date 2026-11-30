---
url: /de/mod/mistral.md
---
# x mistral

Die von Mistral angebotenen KI-Dienste nutzen


::: tip
- Mistral-API-Key erhalten: mistral: https://console.mistral.ai/api-keys/
- In einer interaktiven Umgebung kann `x mistral init` zur Initialisierung der Konfiguration verwendet werden. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x mistral --cfg apikey=<apikey>` aus, um einen API-Key hinzuzufügen.
:::


## Beispiele

Den Inhalt der Datei ins Chinesische übersetzen

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Den Dateiinhalt ins Chinesische übersetzen（mit Alias）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Alle Modelle auflisten

```sh
x mistral model ls
```
## Einführung



Das Mistral-Modul ist die Kommandozeilen-App für die großen Modelle von Mistral, angetrieben von x-cmd und umgesetzt vor allem mit posix shell, awk und curl.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mistral init](/de/mod/mistral/init.md) | Die Konfiguration im interaktiven Modus initialisieren |
| [x mistral --cur](/de/mod/mistral/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x mistral --cfg](/de/mod/mistral/--cfg.md) | Konfigurationseinträge wie apikey usw. verwalten |
| [x mistral chat](/de/mod/mistral/chat.md) | Mit Mistral chatten |
| [x mistral model](/de/mod/mistral/model.md) | Anzeigen und Verwalten von Modellen |
