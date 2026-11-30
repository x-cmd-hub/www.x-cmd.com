---
url: /de/mod/qywx/cookbook-1.md
---

# x qywx - Nachrichten über den Gruppenbot senden

## Ersteinrichtung: Webhook-URL festlegen

Um Nachrichten über Gruppenbots zu senden, brauchst du zuerst eine Webhook-URL. Gehe dafür so vor:

::::ul
:::li Bot hinzufügen
Klicke in deinem WeCom-Gruppenchat oben rechts auf die "..."-Schaltfläche
:::

:::li Gruppenbot hinzufügen auswählen
Wähle "Gruppenbot hinzufügen"
:::

:::li Webhook-URL abrufen
Nach erfolgreicher Erstellung findest du die Webhook-URL auf der Detailseite des Bots
:::
::::

Sobald du die Webhook-URL hast, verwendest du den Befehl `init` und fügst die Webhook-URL an der angegebenen Stelle ein, um die Ersteinrichtung schnell abzuschließen.

```sh
x qywx init
```

![x qywx init](/de/image/mod/qywx.init.webp)

::: tip
Du kannst die Webhook-URL auch mit dem folgenden Befehl hinzufügen
:::

Alternativ kannst du die Webhook-URL auch mit diesem Befehl hinzufügen:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## Einfache Textnachrichten senden

Nach abgeschlossener Ersteinrichtung kannst du ganz leicht Nachrichten an den Gruppenchat senden, indem du Nachrichtentyp und Inhalt angibst.

```sh
x qywx send --text "x-cmd neue Version erfolgreich veröffentlicht"
```

![x qywx send --text](/de/image/mod/qywx.1_1.webp)
![text](/de/image/mod/qywx.1_2.webp)

## Markdown-Nachrichten senden

Wenn du Nachrichten formatierter senden möchtest, kannst du das Markdown-Format verwenden.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/de/image/mod/qywx.2_1.webp)
![markdown](/de/image/mod/qywx.2_2.webp)

## Rich-Text-Nachrichten senden

Wenn du Rich-Text-Nachrichten mit Bildern und Links senden möchtest, verwende den folgenden Befehl:

```sh
x qywx send --richtext \
   --title "Demo von qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Willkommen auf der Website von x-cmd, dort findest du alle Details."
```

![x qywx send --richtext](/de/image/mod/qywx.3_1.webp)
![richtext](/de/image/mod/qywx.3_2.webp)

## Mit verschiedenen Gruppenbots Nachrichten senden

`x qywx` kann je nach Bedarf Nachrichten über verschiedene Gruppenbots senden.

### Den Parameter `--webhook` verwenden

Wenn du vorübergehend die Webhook-URL eines anderen Gruppenbots verwenden willst, kommt der Parameter `--webhook` zum Einsatz.

```sh
x qywx send --text --webhook <webhook> "Ein Test"
```

![x qywx send --webhook](/de/image/mod/qywx.4_1.webp)

### Konfigurationsprofil verwenden

Zusätzlich kannst du verschiedene Gruppenbots über Konfigurationsprofile verwalten.
Erstelle zunächst ein Profil mit dem Namen xbot und speichere die gewünschte `<webhook>` in diesem Profil:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

Danach kannst du Nachrichten mit der im Profil `xbot` hinterlegten Webhook-URL senden:

```sh
# Das Präfix `:` gibt an, welches Profil verwendet wird
x qywx :xbot send --text "Ein Test"
```

![x qywx :xbot](/de/image/mod/qywx.5_1.webp)
![xbot](/de/image/mod/qywx.5_2.webp)

So kannst du schnell zu anderen Bots wechseln, ohne die globale Konfiguration zu ändern.
