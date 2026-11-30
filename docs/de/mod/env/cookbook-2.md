---
url: /de/mod/env/cookbook-2.md
---

# x env (2) - Software-Tools verwalten und aktualisieren

## Installierte Software aktualisieren

`x env` vereinfacht die Softwareverwaltung. Wenn du installierte Software-Tools aktualisieren musst, um neue Funktionen zu nutzen oder bekannte Fehler zu beheben, nutze den Befehl `x env upgrade`.

Zum Beispiel `deno` aktualisieren:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] Ausgabe von x env upgrade -->
![x env upgrade](/de/image/mod/env.2_1.webp)

## Global aktivierte Software-Tools ansehen

Damit du die mit `x env use` installierten Software-Tools bequem ansehen kannst, bietet `x env ls` in interaktiven Umgebungen standardmäßig eine interaktive App an.

```sh
x env ls
```

<!-- [image] Interaktive App von x env ls -->
![x env ls 1](/de/image/mod/env.2_2.webp)
<!-- [image] Schnellmenü für den nächsten Schritt von x env ls -->
![x env ls 2](/de/image/mod/env.2_3.webp)

- In der interaktiven App:
    - **Echtzeitsuche:** Tippe Schlüsselwörter in das Eingabefeld, um gezielt nach bestimmten Software-Tools zu suchen.
    - **Schnellmenü:** Nach der Auswahl eines Software-Tools erscheint beim Drücken der Eingabetaste eine Reihe von Optionen, etwa die Software zu aktualisieren oder zu löschen.

Wenn du lieber eine einfache Listenansicht möchtest, nutze Folgendes:

```sh
x env ls | cat
```

<!-- [image] Listenansicht von x env ls -->
![x env ls 3](/de/image/mod/env.2_4.webp)

Damit wird eine Liste Zeile für Zeile ausgegeben, sodass du schnell siehst, welche Software-Tools in der globalen Umgebung aktiviert sind.

## Alle installierten Software-Tools auflisten

Um alle installierten Software-Tools zu sehen, unabhängig davon, ob sie global aktiviert sind, nutze die Option `-i`:

```sh
x env ls -i
```

---
[Mehr] Weitere Informationen zum Modul env findest du auf der Website von x-cmd – x-cmd.com/mod/env
