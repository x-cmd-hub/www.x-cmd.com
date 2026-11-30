---
url: /de/mod/telegram/cookbook-1.md
---

# x telegram - Nachrichten über den Telegram-Gruppenbot senden

## Erste Konfiguration: Bot-Token und Chat-ID einrichten

Um Nachrichten über den Telegram-Bot zu senden, brauchst du zuerst deinen Bot-Token und deine Chat-ID. Gehe dafür so vor:

::::ol
:::li Telegram-Bot erstellen
Suche in Telegram nach `BotFather` und folge dessen Anweisungen, um einen neuen Bot zu erstellen. Du erhältst einen eindeutigen Bot-Token
:::

:::li Chat-ID ermitteln
Mit Online-Werkzeugen oder der Telegram Bot API bekommst du die Chat-ID deiner Zielgruppe oder deines Kanals. Die Chat-ID ist eine Zahl, mit der deine Zielgruppe oder dein Kanal identifiziert wird
:::
::::

Wenn du Bot-Token und Chat-ID hast, kannst du die Ersteinrichtung mit dem Befehl `init` oder dem Befehl `--cfg` abschließen. Der Befehl `init` führt dich Schritt für Schritt durch die Eingabe der Informationen.

```sh
x telegram init
```

**Telegram-Bilddemo**

::: tip
Du kannst Bot-Token und Chat-ID auch direkt mit dem Befehl --cfg hinzufügen
:::

Du kannst Bot-Token und Chat-ID auch direkt mit dem Befehl `--cfg` hinzufügen:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Einfache Textnachrichten senden

Nach Abschluss der Ersteinrichtung kannst du einfache Textnachrichten senden:

```sh
x telegram send --text "x-cmd neue Version erfolgreich veröffentlicht!"
```

**Telegram-Bilddemo**

## Bildnachrichten senden

Um Bildnachrichten zu senden, musst du den Pfad der Bilddatei angeben:

```sh
x telegram send --image --file_path ./image.jpg
```

**Telegram-Bilddemo**

## Andere Nachrichtentypen senden

`x telegram` unterstützt verschiedene Nachrichtentypen: Video, Audio, Dokumente und mehr. Die vollständige Befehlsliste mit Parameterbeschreibungen findest du unter `x telegram --help`. Zum Beispiel so sendest du ein Video:

```sh
x telegram send --video --file_path ./video.mp4
```

## Mit anderen Bots oder Gruppen senden

`x telegram` kann Konfigurationen für mehrere Bots und Gruppen verwalten.

### Die Parameter `--token` und `--chat_id` verwenden

Du kannst vorübergehend andere Bot-Tokens und Chat-IDs angeben, um Nachrichten zu senden:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "Eine Testnachricht"
```

**Telegram-Bilddemo**

### Konfigurationsprofil verwenden

Ähnlich wie bei `qywx` kannst du Konfigurationsprofile anlegen, um mehrere Bots und Gruppen zu verwalten.

Erstelle zuerst ein Profil mit dem Namen `mybot` und speichere Bot-Token und Chat-ID in diesem Profil:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Danach kannst du Nachrichten über das Profil `mybot` senden:

```sh
x telegram :mybot send --text "Eine Testnachricht von mybot"
```

**Telegram-Bilddemo**

::: warning
Denke daran, `<your_bot_token>` und `<your_chat_id>` durch deinen echten Bot-Token und deine echte Chat-ID zu ersetzen
:::
