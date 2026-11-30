---
url: /de/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - PATH-Variable verwalten

## PATH-Verzeichnisse interaktiv ansehen

Nach der Ausführung des Befehls `x path` stellt **x-cmd** eine interaktive App bereit, in der du die durch PATH aufgenommenen Verzeichnisse und weitere Detailinformationen ansehen kannst.

```sh
x path
```

![x path](/de/image/mod/path.1_1.webp)

In der interaktiven App zeigt die linke Spalte die durch PATH aufgenommenen Verzeichnisse, die rechte Spalte die in diesen Verzeichnissen enthaltenen ausführbaren Dateien. Die App erlaubt außerdem, weitere Informationen zu den ausführbaren Dateien aufzurufen.

::: tip
Nach der Auswahl eines Eintrags und dem Druck auf Enter stellt x-cmd ein Menü mit Folgeaktionen bereit, etwa in das gewählte Verzeichnis wechseln oder das gewählte Verzeichnis aus PATH entfernen.
:::

## Mit dem Unterbefehl rm Verzeichnisse aus PATH entfernen

`x path` wirkt nur auf die PATH-Variable in der aktuellen Sitzungsumgebung; die PATH-Variable in der globalen Umgebung bleibt unberührt.

Zum Beispiel, um das Verzeichnis `/opt/homebrew/bin`, das in der aktuellen Sitzungsumgebung durch die PATH-Variable aufgenommen wurde, zu entfernen:

```sh
x path rm /opt/homebrew/bin
```

## Mit dem Unterbefehl uniq doppelte Verzeichnisse aus PATH entfernen

Wenn mehrere identische Verzeichnisse in PATH vorhanden sind, entfernt der Befehl `x path rm <dir>` alle Instanzen dieses Verzeichnisses aus PATH.

Wenn du doppelte Verzeichnisse entfernen möchtest, bereinigt der Befehl `x path uniq` schnell und bequem auf:

```sh
x path uniq
```

::: info
x path uniq entfernt doppelte Verzeichnisse schnell aus PATH und hält PATH sauber
:::
