---
url: /de/mod/dingtalk/cookbook-1.md
---

# x dingtalk - Nachrichten über den DingTalk-Gruppenbot senden

## Konfiguration initialisieren, Webhook-URL setzen

Um Nachrichten über den DingTalk-Gruppenbot zu senden, brauchst du zuerst die Webhook-URL. Gehe dafür so vor:

::::ul
:::li Bot hinzufügen
Klicke in deiner DingTalk-Gruppe auf den "..."-Button in der rechten oberen Ecke
:::

:::li Intelligenten Gruppenassistenten auswählen
Wähle "Intelligenten Gruppenassistenten" -> "Bot hinzufügen"
:::

:::li Eigenen Bot erstellen
Wähle "Eigenen Bot" und folge den Hinweisen, um die Erstellung abzuschließen. Nach erfolgreicher Erstellung findest du die Webhook-URL auf der Detailseite des Bots
:::
::::

Sobald du die Webhook-URL hast, kannst du mit dem Befehl `init` die Webhook-URL an die vorgesehene Stelle einfügen und so die Initialisierung schnell abschließen.

```sh
x dingtalk init
```

**Bilddemo**

Alternativ kannst du die Webhook-URL auch mit folgendem Befehl hinzufügen:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Einfache Textnachrichten senden

Nach Abschluss der Initialisierung kannst du ganz leicht Nachrichten an den Gruppenchat senden, indem du Nachrichtentyp und Inhalt angibst.

```sh
x dingtalk send --text "x-cmd neue Version erfolgreich veröffentlicht"
```

**Bilddemo**

## Markdown-Nachrichten senden

Wenn du Nachrichten formatierter senden möchtest, kannst du das Markdown-Format verwenden.

```sh
x dingtalk send --markdown --title "x-cmd neue Version" "## ✅ x-cmd neue Version v1.0.0 erfolgreich veröffentlicht <at>all</at>\nAlle, die **x-cmd** installiert haben, aktualisieren schnell mit `x upgrade`!\n>Webseite: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Hinweis: Die Markdown-Syntax von DingTalk kann sich leicht von der anderer Plattformen unterscheiden. `@all` muss `<at>all</at>` oder eine ähnliche Syntax verwenden.
:::

**Bilddemo**

## Link-Nachrichten senden

DingTalk unterstützt auch das Senden von Link-Nachrichten, was Nutzern den schnellen Zugriff auf verwandte Ressourcen erleichtert.

```sh
x dingtalk send --link \
  --title "x-cmd offizielle Website" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "Willkommen auf der offiziellen x-cmd-Website!"
```

**Bilddemo**

## Rich-Text-Nachrichten senden (ActionCard)

Rich-Text-Nachrichten von DingTalk werden meist in Form einer ActionCard dargestellt, die interaktive Elemente wie Buttons enthalten kann.

```sh
x dingtalk send --sing_action \
  --title "x-cmd neue Version" \
  --text "x-cmd hat eine neue Version veröffentlicht, aktualisiere jetzt!" \
  --btn "Details ansehen" "https://x-cmd.com"
```

::: tip
Hier ist eine ActionCard mit einem einzigen Button gezeigt. Mit `--multi_action` kannst du auch ActionCards mit mehreren Buttons senden.
:::

**Bilddemo**

## Nachrichten mit verschiedenen Gruppenbots senden

`x dingtalk` unterstützt auch das Senden mit verschiedenen Gruppenbots, ähnlich wie `x qywx`. Du kannst mit dem Parameter `--webhook` temporär eine Webhook-URL angeben oder mehrere Bots über Konfigurationsdateien verwalten. (Der Teil mit der Konfigurationsdatei ist identisch mit qywx, du kannst dich auf das Kapitel zu qywx beziehen.)

Mit den obigen Schritten kannst du ganz leicht `x dingtalk` nutzen, um verschiedene Nachrichtentypen an deine DingTalk-Gruppen zu senden. Denke daran, die Bildpfade im Beispiel durch tatsächlich gültige Bildlinks zu ersetzen.
