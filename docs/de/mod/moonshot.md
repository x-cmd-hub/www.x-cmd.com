---
url: /de/mod/moonshot.md
---
# x moonshot

Nutze die von Moonshot bereitgestellten KI-Dienste, das große Modell von Moonshot heißt Kimi


::: tip
- Moonshot API-Schlüssel erhalten: https://platform.moonshot.cn/console/api-keys
- Verwenden Sie `x moonshot init` in einer interaktiven Umgebung, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Sie können auch `x moonshot --cfg apikey=<apikey>` ausführen, um den API-Schlüssel hinzuzufügen.
:::


## Beispiele

Den Inhalt der Datei ins Chinesische übersetzen

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Den Dateiinhalt ins Chinesische übersetzen (mit einem Alias)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Die Anzahl der verbrauchten Tokens berechnen

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

Alle Modelle auflisten

```sh
x moonshot model ls
```
## Einführung



Das Moonshot-Modul ist das Kommandozeilen-Werkzeug für das Moonshot-Modell Kimi, angetrieben von x-cmd und umgesetzt vor allem mit posix shell, awk und curl.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x moonshot init](/de/mod/moonshot/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x moonshot --cur](/de/mod/moonshot/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x moonshot --cfg](/de/mod/moonshot/--cfg.md) | Konfigurationselemente wie apikey usw. verwalten |
| [x moonshot chat](/de/mod/moonshot/chat.md) | Mit moonshot chatten |
| [x moonshot file](/de/mod/moonshot/file.md) | Dateiverwaltung |
| [x moonshot balance](/de/mod/moonshot/balance.md) | Kontostand abfragen |
| [x moonshot model](/de/mod/moonshot/model.md) | Modelle ansehen und verwalten |
