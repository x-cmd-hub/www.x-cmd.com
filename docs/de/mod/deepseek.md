---
url: /de/mod/deepseek.md
---
# x deepseek

DeepSeek KI-Modell verwenden


::: tip
- DeepSeek API-Schlüssel abrufen: https://platform.deepseek.com/api-keys
- Verwenden Sie in einer interaktiven Umgebung `x deepseek init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x deepseek --cfg apikey=<apikey>` aus, um einen API-Schlüssel hinzuzufügen.
:::


## Beispiele

Test der Verwendung des DeepSeek-V3-Modells

```sh
@ds "What is the history of the Great Wall?"
```

Test der Verwendung des DeepSeek-Reasoning-Modells

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x deepseek init](/de/mod/deepseek/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x deepseek --cfg](/de/mod/deepseek/--cfg.md) | Konfigurationselemente wie apikey und model verwalten |
| [x deepseek --cur](/de/mod/deepseek/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x deepseek b](/de/mod/deepseek/b.md) | Aktuelles Guthaben des Benutzers abrufen |
