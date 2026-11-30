---
url: /de/mod/codex/cookbook-3.md
---

# Wie `x codex` Drittanbieter-Modelle einbindet

Standardmäßig nutzt Codex die ChatGPT-Modellfamilie von OpenAI. Für Nutzer in Festlandchina kann der Zugriff auf ChatGPT an Netzwerk- oder Account-Beschränkungen scheitern. Das Modul `x codex` liefert Subcommands wie `zhipu` und `minimax`, mit denen du Codex auf chinesische Drittanbieter-Modelle wie Zhipu AI und MiniMax umstellen kannst - ohne VPN und ohne Auslandskonto, mit schnelleren Antworten und stabilerem Zugriff.

Im Folgenden steht der Integrationsweg für jeden Anbieter.

## Zhipu AI einbinden

Zhipu AI ist einer der führenden Anbieter von Large Language Models in China. Die GLM-Modellfamilie (etwa GLM-5.3) liefert bei Code-Generierung, Wissens-Fragestellungen und ähnlichen Aufgaben zuverlässige Ergebnisse.

### Zhipu API Key holen

::::ol
:::li In der Zhipu AI Open Platform registrieren und anmelden
Besuche die [Zhipu AI Open Platform](https://bigmodel.cn/usercenter/proj-mgmt/apikeys), um ein Konto zu erstellen.
:::

:::li API Key erstellen
Erzeuge auf der Seite "API Keys" einen neuen Schlüssel. Es empfiehlt sich, für verschiedene Projekte eigene Schlüssel zu verwenden, das macht Verwaltung und Nutzungsnachvollzug einfacher.
:::
::::

### Codex starten und Zhipu einbinden

Sobald der Key konfiguriert ist, startest du über die von x-cmd bereitgestellten Shortcut-Befehle.

::::ol
:::li Zhipu über x-cmd konfigurieren
```bash
x zhipu init
# Oder manuell setzen: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Codex starten
```bash
x codex zhipu
```
:::
::::

Auch per Umgebungsvariable starten:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## MiniMax einbinden

### MiniMax API Key holen

::::ol
:::li Die MiniMax Console besuchen
Besuche die [MiniMax Console](https://platform.minimaxi.com/user-center/basic-information/interface-key), um ein Konto zu erstellen.
:::

:::li API Key erstellen
Erzeuge in deinen Kontoeinstellungen einen neuen Schlüssel.
:::
::::

### Codex starten und MiniMax-M3 einbinden

Sobald der Key konfiguriert ist, startest du über die von x-cmd bereitgestellten Shortcut-Befehle.

::::ol
:::li MiniMax über x-cmd konfigurieren
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Codex starten
```bash
x codex minimax
```
:::
::::

Auch per Umgebungsvariable starten:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

Sobald das eingerichtet ist, nutzt Codex das Modell des jeweiligen Anbieters, um Programmieraufträge zu bearbeiten. Die Bedienung ist nahezu identisch mit der der nativen ChatGPT-Modelle, es kommen keine neuen Kommandozeilenbefehle dazu.
