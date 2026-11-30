---
url: /de/mod/deepseek/cookbook-1.md
---

# x deepseek - DeepSeek KI-Dienst in der Kommandozeile integrieren

## DeepSeek API-KEY holen

Für neue Nutzer stellt `DeepSeek` ein kostenloses API-Kontingent im Wert von `10` RMB bereit, damit du den KI-Dienst ausprobieren kannst.

::: tip
Nach der Registrierung und dem Login in deinem DeepSeek-Konto findest du den API Key unter https://platform.deepseek.com/api_keys
:::

Nach der Registrierung und dem Login in dein `DeepSeek`-Konto erhältst du den `DeepSeek API Key` unter [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

So kommst du daran:

::::ol
:::li Die Seite mit den API Keys öffnen
Öffne die Webseite [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)
:::

:::li Einen neuen API Key anlegen
Klicke im Menü links auf `API keys` -> Klicke auf die Schaltfläche `Create new API key`
![deepseek.api_key_1.webp](/de/image/mod/deepseek.api_key_1.webp)
:::

:::li Namen eintragen und anlegen
Trage im Popup-Formular den `Name` ein -> Klicke auf die Schaltfläche `Create API key`
![deepseek.api_key_2.webp](/de/image/mod/deepseek.api_key_2.webp)
:::

:::li Den API Key kopieren
Klicke nach dem erfolgreichen Anlegen auf die Schaltfläche `Copy`, um die `API keys` in die Zwischenablage zu kopieren
![deepseek.api_key_3.webp](/de/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
Bewahre deinen API Key sicher auf und gib ihn nicht weiter.
:::

## x-cmd-Konfiguration für deepseek initialisieren

`x-cmd` bietet bequeme Befehle, um den Dienst `DeepSeek` einzurichten und die `AI`-Funktionen von `DeepSeek` direkt aus der Kommandozeile zu nutzen.

Führe den folgenden Befehl aus, um die Konfiguration schnell abzuschließen:

```sh
x deepseek init
```

![init.webp](/de/image/mod/deepseek.init.webp)

Nach dem Ausführen siehst du eine TUI-Konfigurationsoberfläche. Dort musst du nur den erhaltenen `DeepSeek API Key` an der vorgesehenen Stelle einfügen, anschließend zu `execute` navigieren und die Eingabetaste drücken, um die Initialisierung abzuschließen.

## Den DeepSeek KI-Dienst nutzen

`x-cmd` stellt den Befehl `@ds` bereit, um den `AI`-Dienst von `DeepSeek` in der Kommandozeile zu nutzen.

::::ul
:::li Sofortige Hilfe und Antworten bekommen
```sh
@ds "Ein Befehl: den Eigentümer einer Datei ändern"
```
![deepseek.chat_1](/de/image/mod/deepseek.chat_1.en.webp)
:::

:::li Code-Dateien auslegen lassen
```sh
@ds -f ./code.py "Prüfe, ob der Code mögliche Probleme hat"
```
![deepseek.chat_2](/de/image/mod/deepseek.chat_2.en.webp)
:::

:::li Ergebnisse von Befehlen analysieren
```sh
jq --help | @ds
jq --help | @ds "Wie extrahiere ich die Werte bestimmter Felder aus JSON-Dateien"
```
![deepseek.chat_3](/de/image/mod/deepseek.chat_3.en.webp)
:::
::::

Mit den oben gezeigten Methoden bindest du `DeepSeek AI` in deinen Workflow ein und kannst `DeepSeek AI` bei der Entwicklungsarbeit jederzeit und überall einsetzen.

---

[Mehr] Wenn du mehr über das deepseek-Modul erfahren möchtest, besuche die offizielle x-cmd-Website - x-cmd.com/mod/deepseek
