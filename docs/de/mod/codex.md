---
url: /de/mod/codex.md
---
# x codex

codex ist ein auf Terminal basierender KI-Programmierassistent, der von OpenAI entwickelt wurde.

Er verbindet sich mit der OpenAI-API, um Ihre lokale Codebasis zu verstehen, Shell-Befehle auszuführen, Patches zu erzeugen und Sie bei Entwicklungsaufgaben durch dialogbasierte Eingaben zu unterstützen.

Durch sichere Ausführung, Genehmigungsstrategien und kontextbezogenes Codeverständnis verbessert codex die Entwicklungserfahrung, indem es leistungsfähige KI-Unterstützung direkt in Ihr Terminal bringt.

Projekt: https://github.com/openai/codex

## Beispiele

Interaktiven Chat-Modus starten

```sh
x codex
```

Code mit einem Prompt in natürlicher Sprache erzeugen

```sh
x codex e "用 Rust 实现冒泡排序"
```

Einen in natürlicher Sprache beschriebenen Befehl ausführen

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Bei Codex mit einem angegebenen API-Key anmelden

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Codex mit einem bestimmten Modell ausführen

```sh
x codex --model gpt-4.1
```

Erzeugte Befehle in einer Sandbox mit Lesezugriff ausführen

```sh
x codex --sandbox read-only
```

Vollautomodus aktivieren (Genehmigung nur bei Fehler anfordern)

```sh
x codex --full-auto
```

Websuche aktivieren und die neuesten Rust-Async-Bibliotheken abfragen

```sh
x codex --search "最新的 Rust async 库"
```

Den Skill-Mechanismus in die Codex-Umgebung auf Benutzerebene injizieren

```sh
x codex skill
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x codex deepseek](/de/mod/codex/deepseek.md) | codex starten und mit dem DeepSeek-Modell verbinden. |
| [x codex kimi](/de/mod/codex/kimi.md) | codex starten und mit dem kimi-k2-Modell verbinden. |
| [x codex zhipu](/de/mod/codex/zhipu.md) | codex starten und mit dem zhipu-Modell verbinden. |
| [x codex minimax](/de/mod/codex/minimax.md) | codex starten und mit dem MiniMax-Modell verbinden. |
| [x codex doubao](/de/mod/codex/doubao.md) | codex starten und mit dem doubao-Modell verbinden. |
| [x codex skill](/de/mod/codex/skill.md) | Skill-Mechanismus in Codex auf Benutzerebene verwalten |
