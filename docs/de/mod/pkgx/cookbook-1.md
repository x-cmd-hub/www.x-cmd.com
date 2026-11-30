---
url: /de/mod/pkgx/cookbook-1.md
---

# x pkgx - Schluss mit mühsamen Installationen, Werkzeuge sofort starten

Müde vom Einrichten von Entwicklungsumgebungen und vom Installieren von Abhängigkeiten? Machst du dir Sorgen wegen Versionskonflikten zwischen verschiedenen Projekten? Das Modul `x pkgx` bringt dir ein völlig neues Erlebnis! Aufbauend auf dem leistungsstarken `pkgx` ([pkgx.dev](https://pkgx.dev)) kannst du tausende Open-Source-Werkzeuge abrufen und starten, ohne vorher etwas installieren oder konfigurieren zu müssen. Stell dir vor, jedes benötigte Werkzeug mit einem einzigen Befehl zu starten – wie Zauberei!

## Interaktive Erkundung: Dein tragbares Werkzeugkasten

Du willst wissen, welche tollen Werkzeuge `pkgx` unterstützt? Tippe einfach in dein Terminal:

```sh
x pkgx
```

::: tip
Das startet eine interaktive Oberfläche (gleichwertig zu `x pkgx ls`) und listet alle verfügbaren Pakete auf
:::

Damit startet eine interaktive Oberfläche, die alle verfügbaren Pakete auflistet. Du kannst ganz bequem stöbern und suchen, genau wie beim Einkaufen im App Store. Schluss mit endlosen Websuchen – `x pkgx` bringt die ganze Welt der Open-Source-Werkzeuge an deine Fingerspitzen!

![x pkgx](/de/image/mod/pkgx.1_1.webp)

![x pkgx](/de/image/mod/pkgx.1_2.webp)

## Sofortige Ausführung: Direkt zum Befehl, ohne Warten

Das Coolste an `pkgx` ist die "sofortige Ausführung". Angenommen, du willst mit der JavaScript-Laufzeitumgebung `bun` ein Stück Code ausführen, hast sie aber nicht installiert. Kein Problem! Mit `x pkgx` machst du das so:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
x pkgx bereitet die bun-Laufzeitumgebung automatisch und bei Bedarf im Hintergrund vor und führt dann deinen angegebenen Befehl aus
:::

Siehst du? `x pkgx` bereitet die `bun`-Laufzeitumgebung automatisch und bei Bedarf im Hintergrund vor und führt dann deinen Befehl `bun --eval '...'` aus. Der ganze Vorgang erfordert kein manuelles Herunterladen, Installieren oder Konfigurieren von Umgebungsvariablen. Benutzen und wieder verschwinden, keine Spuren hinterlassen – dein System bleibt sauber und aufgeräumt. Perfekt für schnelle Tests, zum Ausführen von Skripten oder um in verschiedenen Projekten mit bestimmten Werkzeugversionen zu arbeiten!

## Dynamische Umgebung: Bei Bedarf laden, nach Bedarf ergänzen

Manchmal brauchst du in deiner aktuellen Shell-Sitzung vorübergehend alle Befehle eines Werkzeugs, nicht nur einen einzelnen Aufruf. Zum Beispiel willst du im aktuellen Terminal frei mit dem mächtigen Fuzzy-Suchwerkzeug `fzf` arbeiten. `x pkgx` erledigt das ganz leicht:

```sh
eval "$(x pkgx +fzf)"
```

Nach der Ausführung dieses Befehls fügt `pkgx` `fzf` clever zu deiner aktuellen Shell-Umgebung hinzu. Jetzt kannst du direkt `fzf`-Befehle eingeben und alle Funktionen nutzen, als hättest du es auf deinem System installiert. Wenn du diese Shell schließt oder eine neue öffnest, verschwindet diese temporäre Erweiterung wieder, ohne dass dein System dauerhaft verändert wird. Dieses "Bei Bedarf laden" ist sowohl flexibel als auch sicher.

::: tip
Mit `eval "$(x pkgx +fzf)"` fügst du Werkzeuge vorübergehend zu deiner aktuellen Shell-Umgebung hinzu
:::

---

Das Modul `x pkgx` öffnet die Tür zu einer neuen Welt des bequemen und effizienten Werkzeugeinsatzes. Ob interaktive Erkundung, sofortige Ausführung, dynamische Umgebungserweiterung oder nahtlose Integration mit nativen Befehlen – all das soll deinen Entwicklungsworkflow vereinfachen, damit du dich auf das wirklich Wichtige konzentrieren kannst: das Erschaffen! Probiere `x pkgx` jetzt aus und erlebe die Zukunft der Kommandozeilenwerkzeuge!
