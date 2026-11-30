---
url: /de/mod/feishu/abot.md
---
# x feishu abot

Nachrichten senden und den Listener-Dienst mit dem Feishu intelligenten Bot verwalten

## Beispiele

Textnachrichten mit dem intelligenten Bot senden

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Mit dem intelligenten Bot auf eine bestimmte Nachricht antworten

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Füge der angegebenen Nachricht eine Emoji-Reaktion hinzu

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Eine Emoji-Reaktion von einer angegebenen Nachricht entfernen

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

Den intelligenten Bot-Listener-Dienst starten

```sh
x feishu abot service start
```

Pfad der Datendatei für den angegebenen Chat anzeigen

```sh
x feishu abot data which <chat_id>
```

Grundinformationen der aktuellen App abrufen

```sh
x feishu abot info
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Grundinformationen der Feishu-App abrufen |
| [x feishu abot send](#x-feishu-abot-send) | Nachrichten mit dem Feishu intelligenten Bot senden |
| [x feishu abot reply](#x-feishu-abot-reply) | Mit dem Feishu intelligenten Bot auf eine bestimmte Nachricht antworten |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Emoji-Reaktionen auf Nachrichten verwalten |
| [x feishu abot service](#x-feishu-abot-service) | Listener-Dienst des intelligenten Bots verwalten |
| [x feishu abot data](#x-feishu-abot-data) | Datendateien des intelligenten Bots verwalten |


### x feishu abot info

Grundinformationen der Feishu-App abrufen



::: tip app_id ist die eindeutige Kennung einer Feishu-App (Format: cli_xxxxx) und wird beim Erstellen der App auf der Feishu Open Platform erhalten
Ohne --appid wird me verwendet, was einer Abfrage der aktuell konfigurierten App entspricht

Für die Abfrage anderer Apps ist der Bereich „Get app info“ (admin:app.info:readonly) erforderlich
:::

::: tip open_id (Standard) — identifiziert einen Benutzer innerhalb der aktuellen App; derselbe Benutzer hat in verschiedenen Apps unterschiedliche open_ids
--id_type legt den ID-Typ der Benutzerfelder in der Antwort fest (z. B. creator_id, owner_id)


union_id — identifiziert einen Benutzer innerhalb der Apps desselben Anbieters, nützlich, um denselben Benutzer über Apps hinweg zu korrelieren

user_id — identifiziert einen Benutzer innerhalb eines Mandanten; in allen Apps des Mandanten gemeinsam (erfordert den Scope contact:user.employee_id:readonly)

Behalten Sie in den meisten Fällen das Standard-open_id bei; wechseln Sie erst, wenn Sie Benutzer über Apps oder Mandanten hinweg korrelieren müssen
:::


- **Beispiele**:

Informationen zur aktuellen App abrufen (entspricht --appid me)

```sh
x feishu abot info
```

Informationen einer bestimmten App abrufen

```sh
x feishu abot info --appid <app_id>
```

- **Verwendung**:

```sh
x feishu abot info [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | App-ID (standardmäßig me, also die aktuelle App) |
| `--lang` &lt;lang&gt; |  | Sprache (zh_cn / en_us / ja_jp, Standard zh_cn) |
| `--id_type` &lt;id_type&gt; |  | Benutzer-ID-Typ (open_id / union_id / user_id, Standard open_id) |


### x feishu abot send

Nachrichten mit dem Feishu intelligenten Bot senden


- **Beispiele**:

Textnachricht an den angegebenen Chat senden

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Bildnachricht an den angegebenen Chat senden

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Datei an den angegebenen Chat senden

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Eine Markdown-Karte aus einer Datei senden (vollständiges Markdown einschließlich Codeblöcken und Tabellen)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Textnachrichten an den angegebenen Chat senden |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Bildnachrichten an den angegebenen Chat senden |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Dateien an den angegebenen Chat senden |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Eine Markdown-Kartennachricht senden (interaktive Feishu Schema 2.0-Karte, unterstützt vollständiges Markdown einschließlich Codeblöcken und Tabellen) |


### x feishu abot send --text

Textnachrichten an den angegebenen Chat senden


- **Beispiele**:

Textnachricht an den angegebenen Chat senden

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Mit --messageid wird auf diese Nachricht geantwortet, statt gesendet

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Textnachricht senden und in der Datendatei speichern

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Verwendung**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat-ID |
| `--messageid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID; wenn gesetzt, wird als Antwort auf diese Nachricht gesendet (nutzt die Reply-API; --chatid kann entfallen) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei protokollieren |


### x feishu abot send --image

Bildnachrichten an den angegebenen Chat senden


- **Beispiele**:

Bildnachricht an den angegebenen Chat senden

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Bild senden und in der Datendatei speichern

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Verwendung**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat-ID |
| `--messageid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID; wenn gesetzt, wird als Antwort auf diese Nachricht gesendet (nutzt die Reply-API; --chatid kann entfallen) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--fp` | Eine lokale Kopie des Bildes speichern und seinen Pfad in der Datendatei aufzeichnen |


### x feishu abot send --file

Dateien an den angegebenen Chat senden


- **Beispiele**:

Datei an den angegebenen Chat senden

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Datei senden und in der Datendatei speichern

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Verwendung**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat-ID |
| `--messageid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID; wenn gesetzt, wird als Antwort auf diese Nachricht gesendet (nutzt die Reply-API; --chatid kann entfallen) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x feishu abot send --card

Eine Markdown-Kartennachricht senden (interaktive Feishu Schema 2.0-Karte, unterstützt vollständiges Markdown einschließlich Codeblöcken und Tabellen)


- **Beispiele**:

Eine Markdown-Datei als Karte senden (häufigster Fall)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Eine einzeilige Markdown-Zeichenkette senden (fett, Links, Emoji unterstützt)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Befehlsausgabe von stdin als Kartenkörper weiterleiten

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Verwendung**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat-ID |
| `--messageid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID; wenn gesetzt, wird als Antwort auf diese Nachricht gesendet (nutzt die Reply-API; --chatid kann entfallen) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Markdown-Inhalt aus einer Datei lesen |
| `--fp` | Gesendeten Karteninhalt in der Datendatei protokollieren |
| `-j`, `--json` | Roh-JSON-Antwort von der Feishu-API ausgeben |


### x feishu abot reply

Mit dem Feishu intelligenten Bot auf eine bestimmte Nachricht antworten


- **Beispiele**:

Auf die angegebene Nachricht antworten

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Auf die angegebene Nachricht als Thread antworten

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Verwendung**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Textinhalt antworten (Markdown wird unterstützt) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID der Nachricht, auf die geantwortet werden soll |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--thread` | Als Thread-Antwort antworten |
| `-j`, `--json` | Roh-JSON-Antwort von der Feishu-API ausgeben |


### x feishu abot reaction

Emoji-Reaktionen auf Nachrichten verwalten



::: tip Verfügbare Werte für emoji_type finden Sie in der Feishu-Emoji-Referenz:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Häufige Werte: SMILE, THUMBSUP, DONE, OK, HEART usw.

add gibt eine reaction_id zurück, die rm benötigt; Sie können nur selbst hinzugefügte Reaktionen entfernen
:::


- **Beispiele**:

Füge der angegebenen Nachricht eine THUMBSUP-Reaktion hinzu

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Die angegebene Emoji-Reaktion aus der Nachricht entfernen

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Füge der angegebenen Nachricht eine Emoji-Reaktion hinzu |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Eine Emoji-Reaktion von einer angegebenen Nachricht entfernen |


### x feishu abot reaction add

Füge der angegebenen Nachricht eine Emoji-Reaktion hinzu


- **Beispiele**:

Füge der angegebenen Nachricht eine THUMBSUP-Reaktion hinzu

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Füge der angegebenen Nachricht eine SMILE-Reaktion hinzu

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Verwendung**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Emoji-Typ (z. B. SMILE, THUMBSUP, DONE) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-j`, `--json` | Roh-JSON-Antwort von der Feishu-API ausgeben |


### x feishu abot reaction rm

Eine Emoji-Reaktion von einer angegebenen Nachricht entfernen


- **Beispiele**:

Die angegebene Emoji-Reaktion aus der Nachricht entfernen

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Verwendung**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID der zu löschenden Reaktion (wird von reaction add zurückgegeben) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | Ziel-Nachrichten-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-j`, `--json` | Roh-JSON-Antwort von der Feishu-API ausgeben |


### x feishu abot service

Listener-Dienst des intelligenten Bots verwalten



::: tip Es gibt zwei Überwachungsmodi:
1. --admin — Privatchatmodus (Standard), überwacht Privatchats zwischen dem Bot-Ersteller und dem Bot

   Beim ersten Start muss die owner chat_id konfiguriert werden, Dienstname: x-feishu-admin-listener

   Konfigurationsbefehl: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Gruppenchatmodus

   Ohne chat_id: ruft automatisch die gesamte Gruppenliste ab und überwacht jede Gruppe, Dienstname: x-feishu-group-listener

   Mit chat_id: überwacht die angegebene Gruppe, Dienstname: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
So erhalten Sie die chat_id: Seite -&gt; Einstellungen oben rechts -&gt; Unten finden
:::


- **Beispiele**:

Listener-Dienst starten (privater Chat-Modus)

```sh
x feishu abot service start
```

Im privaten Chat-Modus starten

```sh
x feishu abot service start --admin
```

Im Gruppenchat-Modus starten und alle Gruppen abhören

```sh
x feishu abot service start --group
```

Im Gruppenchat-Modus starten und Nachrichten der angegebenen Gruppe abhören

```sh
x feishu abot service start --group <chat_id>
```

Listener-Dienst beenden (privater Chat-Modus)

```sh
x feishu abot service stop
```

Listener-Dienst im Gruppenchat-Modus beenden

```sh
x feishu abot service stop --group
```

Status des Listener-Dienstes prüfen (privater Chat-Modus)

```sh
x feishu abot service status
```

Status des Dienstes für den Gruppenchat-Modus prüfen

```sh
x feishu abot service status --group
```

Listener-Dienst neu starten (privater Chat-Modus)

```sh
x feishu abot service restart
```

Serviceprotokolle für den angegebenen Chat anzeigen

```sh
x feishu abot service log <chat_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Intelligenten Bot-Listener-Dienst starten |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Intelligenten Bot-Listener-Dienst beenden |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Listener-Dienst des intelligenten Bots neu starten |
| [x feishu abot service status](#x-feishu-abot-service-status) | Status des intelligenten Bot-Listener-Dienstes anzeigen |
| [x feishu abot service log](#x-feishu-abot-service-log) | Protokolle des Listener-Dienstes des intelligenten Bots anzeigen |


### x feishu abot service start

Intelligenten Bot-Listener-Dienst starten


- **Beispiele**:

Intelligenten Bot-Listener-Dienst starten (privater Chat-Modus)

```sh
x feishu abot service start
```

Im privaten Chat-Modus starten

```sh
x feishu abot service start --admin
```

Im Gruppenchat-Modus starten und alle Gruppen abhören

```sh
x feishu abot service start --group
```

Im Gruppenchat-Modus starten und Nachrichten der angegebenen Gruppe abhören

```sh
x feishu abot service start --group <chat_id>
```

- **Verwendung**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--group` |  | Im Gruppenchat-Modus starten; wenn chat_id nicht angegeben ist, alle Gruppen abhören |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--admin` | Im privaten Chat-Modus starten |


### x feishu abot service stop

Intelligenten Bot-Listener-Dienst beenden


- **Beispiele**:

Listener-Dienst beenden (privater Chat-Modus)

```sh
x feishu abot service stop
```

Listener-Dienst im privaten Chat-Modus beenden

```sh
x feishu abot service stop --admin
```

Listener-Dienst im Gruppenchat-Modus beenden

```sh
x feishu abot service stop --group
```

Listener-Dienst für die angegebene Gruppe beenden

```sh
x feishu abot service stop --group <chat_id>
```

- **Verwendung**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--group` |  | Listener-Dienst im Gruppenchat-Modus beenden |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--admin` | Listener-Dienst im privaten Chat-Modus beenden |


### x feishu abot service restart

Listener-Dienst des intelligenten Bots neu starten


- **Beispiele**:

Listener-Dienst neu starten (privater Chat-Modus)

```sh
x feishu abot service restart
```

Im privaten Chat-Modus neu starten

```sh
x feishu abot service restart --admin
```

Im Gruppenchat-Modus neu starten

```sh
x feishu abot service restart --group
```

Für die angegebene Gruppe im Gruppenchat-Modus neu starten

```sh
x feishu abot service restart --group <chat_id>
```

- **Verwendung**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--group` |  | Im Gruppenchat-Modus neu starten |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--admin` | Im privaten Chat-Modus neu starten |


### x feishu abot service status

Status des intelligenten Bot-Listener-Dienstes anzeigen


- **Beispiele**:

Status des Listener-Dienstes prüfen (privater Chat-Modus)

```sh
x feishu abot service status
```

Status des Dienstes für den privaten Chat-Modus prüfen

```sh
x feishu abot service status --admin
```

Status des Dienstes für den Gruppenchat-Modus prüfen

```sh
x feishu abot service status --group
```

Status des Listener-Dienstes für die angegebene Gruppe prüfen

```sh
x feishu abot service status --group <chat_id>
```

- **Verwendung**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--group` |  | Status des Dienstes für den Gruppenchat-Modus prüfen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--admin` | Status des Dienstes für den privaten Chat-Modus prüfen |


### x feishu abot service log

Protokolle des Listener-Dienstes des intelligenten Bots anzeigen


- **Verwendung**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Chat-ID, erhältlich über `x feishu group ls` |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-n` | Letzte n Zeilen anzeigen |
| `-f` | Log-Ausgabe verfolgen |


### x feishu abot data

Datendateien des intelligenten Bots verwalten


- **Beispiele**:

Pfad der Datendatei für den angegebenen Chat anzeigen

```sh
x feishu abot data which <chat_id>
```

Gesendete Nachrichteneinträge ausgeben

```sh
x feishu abot data get <chat_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Gesendete Nachrichteneinträge ausgeben |


### x feishu abot data get

Gesendete Nachrichteneinträge ausgeben


- **Beispiele**:

Gesendete Nachrichteneinträge für den angegebenen Chat ausgeben

```sh
x feishu abot data get <chat_id>
```

- **Verwendung**:

```sh
x feishu abot data get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Chat-ID |
