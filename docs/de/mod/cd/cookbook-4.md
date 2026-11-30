---
url: /de/mod/cd/cookbook-4.md
---

# x cd (4) - Verzeichnis-Alias

## Einen Verzeichnis-Alias setzen

`c -r <...>` ist eine Kurzform für den Befehl `x cd --relm <...>`.

Mit dem folgenden Befehl legst du den Verzeichnis-Alias `xcbin` an, der auf das Verzeichnis `~/.x-cmd.root/bin` zeigt.

```sh
c -r set xcbin ~/.x-cmd.root/bin
```

## Einen Verzeichnis-Alias verwenden

Grundsätzlich gilt: Beginnt ein Pfad mit einem Doppelpunkt `:`, wird ein Verzeichnis-Alias verwendet.

Wenn du zum Beispiel den in Demo 1 festgelegten **Verzeichnis-Alias `xcbin`** benutzt, springst du damit in das Verzeichnis `~/.x-cmd.root/bin`.

```sh
c :xcbin
```

## Vorhandene Verzeichnis-Aliase auflisten

In einem interaktiven Szenario stellt **x-cmd** eine interaktive App bereit, in der du vorhandene Verzeichnis-Aliase schnell durchsuchen und ansehen kannst.

```sh
c -r ls
```

Nachdem du in der interaktiven App eine Option ausgewählt und die Eingabetaste gedrückt hast, erscheint ein weiteres Menü mit Aktionen, etwa in den entsprechenden Ordner wechseln oder den Verzeichnis-Alias löschen.

## Einen Verzeichnis-Alias löschen

Löscht den in Demo 1 festgelegten Verzeichnis-Alias `xcbin`.

```sh
c -r rm xcbin
```
