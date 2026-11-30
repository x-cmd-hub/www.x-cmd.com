---
url: /de/mod/doubao.md
---
# x doubao

Zugriff auf das Doubao-Großmodell über die Volcano-Ark-Plattform


::: tip
- Offizielle Website: https://www.volcengine.com/product/doubao
- Doubao API-Schlüssel erhalten: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- Verwenden Sie in der interaktiven Umgebung `x doubao init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x doubao --cfg apikey=<apikey>` aus, um einen Zugriffsschlüssel hinzuzufügen.
:::


## Beispiele

Testen mit dem Doubao-Sprachmodell

```sh
@doubao "What is the history of the Great Wall?"
```

Testen mit dem Doubao-Modell doubao-seed-1-8-251228

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x doubao init](/de/mod/doubao/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x doubao --cfg](/de/mod/doubao/--cfg.md) | Konfigurationselemente wie apikey und Modell verwalten |
| [x doubao --cur](/de/mod/doubao/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
