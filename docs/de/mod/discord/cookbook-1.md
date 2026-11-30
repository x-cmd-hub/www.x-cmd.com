---
url: /de/mod/discord/cookbook-1.md
---

# x discord - Nachrichten über den Discord-Gruppenbot senden

## Konfiguration initialisieren, Webhook-URL setzen

Um Nachrichten über den Discord-Gruppenbot zu senden, brauchst du zuerst die Webhook-URL. Gehe dafür so vor:

::::ol
:::li Kanaleinstellungen öffnen
Suche in deinem Discord-Server den Kanal, in den du Nachrichten senden möchtest
:::

:::li Einstellungen öffnen
Klicke auf das Zahnradsymbol (Einstellungen) in der rechten oberen Ecke des Kanals
:::

:::li Webhook erstellen
Wähle "Webhook" im Menü links -> Klicke auf "Create Webhook"
:::

:::li Konfigurieren und speichern
Lege einen Namen und ein Avatar für deinen Webhook fest (optional) und klicke dann auf "Create". Du siehst die generierte Webhook-URL
:::
::::

Sobald du die Webhook-URL hast, kannst du mit dem Befehl `init` die Webhook-URL an die vorgesehene Stelle einfügen und so die Initialisierung schnell abschließen.

```sh
x discord init
```

**Discord-Bilddemo**

::: tip
Du kannst die Webhook-URL auch mit dem folgenden Befehl hinzufügen
:::

Du kannst die Webhook-URL auch mit dem folgenden Befehl hinzufügen:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Einfache Textnachrichten senden

Nach Abschluss der Initialisierung kannst du ganz leicht Nachrichten an den Discord-Kanal senden, indem du den Nachrichteninhalt angibst.

```sh
x discord send --text "x-cmd neue Version erfolgreich veröffentlicht!"
```

**Discord-Bilddemo**

## Embedded-Nachrichten senden (Card)

Discord unterstützt reichhaltigere Nachrichtentypen, etwa eingebettete Nachrichten (Card), die Titel, Beschreibungen, Bilder, Felder und weitere Informationen enthalten können.

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "Neue Version veröffentlicht!" \
  --description "x-cmd neue Version v1.0.0 erfolgreich veröffentlicht!" \
  --url "https://x-cmd.com" \
  --color 16711680  # Rot
```

**Discord-Bilddemo**

## Dateien senden

Mit dem Parameter `--file` kannst du lokale Dateien an den Discord-Kanal senden.

```sh
x discord send --file --file_path ./my_image.png
```

**Discord-Bilddemo**

## Nachrichten mit verschiedenen Gruppenbots senden

`x discord` kann je nach Bedarf verschiedene Gruppenbots zum Senden auswählen.

### `--webhook`-Parameter verwenden

Wenn du vorübergehend die Webhook-URL eines anderen Gruppenbots verwenden willst, kommt der Parameter `--webhook` zum Einsatz.

```sh
x discord send --text --webhook <webhook> "Ein Test"
```

**Discord-Bilddemo**

### Profil aus der Konfigurationsdatei verwenden

::: tip
Verwalte verschiedene Discord-Bots über Konfigurationsdateien
:::

Du kannst verschiedene Discord-Bots auch über Konfigurationsdateien verwalten.
Erstelle zunächst ein Profil mit dem Namen `mybot` und speichere die gewünschte `<webhook>`-URL in diesem Profil:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Danach kannst du Nachrichten mit der im Profil `mybot` hinterlegten Webhook-URL senden:

```sh
# Das Präfix `:` gibt an, welches Profil verwendet wird
x discord :mybot send --text "Ein Test"
```

**Discord-Bilddemo**

Auf diesem Weg kannst du schnell zu anderen Bots wechseln, ohne die globale Konfiguration zu ändern.
