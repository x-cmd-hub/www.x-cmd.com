---
url: /de/mod/feishu/cookbook-1.md
---

# x feishu - Nachrichten über den Feishu-Gruppenbot senden

## Konfiguration initialisieren, Webhook-URL festlegen

Um Nachrichten über den Feishu-Gruppenbot zu senden, brauchst du zuerst die Webhook-URL. Gehe dafür diese Schritte durch:

::::ol
:::li Bot hinzufügen
Klicke in deiner Feishu-Gruppe auf den "..."-Button oben rechts
:::

:::li "Bot hinzufügen" auswählen
Wähle "Bot hinzufügen"
:::

:::li Custom Bot auswählen
Wähle "Custom Bot"
:::

:::li Erstellen und URL holen
Nach dem erfolgreichen Erstellen findest du die Webhook-URL auf der Detailseite des Bots (achte darauf, einen Bot der Version `v3` zu wählen)
:::
::::

Hast du die Webhook-URL, kannst du mit dem Befehl `init` die Webhook-URL an die vorgesehene Stelle einfügen und so schnell die Initialisierung abschließen.

```sh
x feishu init
```

**image demo**

Alternativ kannst du die Webhook-URL auch über den folgenden Befehl hinterlegen:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## Einfache Textnachrichten senden

Nachdem die Konfiguration initialisiert ist, kannst du Nachrichten einfach an den Gruppenchat senden, indem du Nachrichtentyp und Inhalt angibst.

```sh
x feishu send --text "x-cmd new version released successfully"
```

**image demo**

## Rich-Text-Nachrichten senden

Feishu-Bots unterstützen Rich-Text-Nachrichten mit Text, Bildern, Links usw.

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## Bildnachrichten senden

Bildnachrichten verschickst du über `image_key`. Die `image_key` bekommst du über die Bild-Upload-Schnittstelle von Feishu.

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## Gruppenkarten-Nachrichten senden

Du kannst Gruppenkarten in Feishu-Gruppen teilen.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## Nachrichten mit unterschiedlichen Gruppenbots senden

`x feishu` kann je nach Bedarf unterschiedliche Gruppenbots zum Senden auswählen.

### Den Parameter `--webhook` verwenden

Wenn du vorübergehend die Webhook-URL eines anderen Gruppenbots verwenden willst, nimm den Parameter `--webhook`.

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### Ein Profil aus der Konfigurationsdatei verwenden

Außerdem kannst du verschiedene Gruppenbots über Konfigurationsdateien verwalten.
Erstelle zuerst ein Profil mit dem Namen `xbot` und speichere die angegebene `<webhook>` in diesem Profil:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

Danach kannst du Nachrichten mit der im `xbot`-Profil konfigurierten Webhook-URL senden:

```sh
# Das Präfix `:` legt fest, welches Profil verwendet wird
x feishu :xbot send --text "A test"
```

**image demo**

So wechselst du schnell zu anderen Bots, ohne die globale Konfiguration zu verändern.

::: warning
Denk daran, alle `/image/mod/feishu.*.webp` durch die tatsächlichen Bildpfade und Dateinamen zu ersetzen.
:::
