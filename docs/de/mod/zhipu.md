---
url: /de/mod/zhipu.md
---
# x zhipu

Zhipu KI-Modell verwenden


::: tip
- Offizielle Zhipu-Website: https://bigmodel.cn
- Zhipu API Key abrufen: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- Verwenden Sie in der interaktiven Umgebung `x zhipu init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x zhipu --cfg apikey=<apikey>` aus, um einen Zugriffs-Apikey hinzuzufügen.
:::


## Beispiele

Testen mit Zhipu-KI-Modellen

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x zhipu init](/de/mod/zhipu/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x zhipu --cfg](/de/mod/zhipu/--cfg.md) | Konfigurationselemente wie apikey und model verwalten |
| [x zhipu --cur](/de/mod/zhipu/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
