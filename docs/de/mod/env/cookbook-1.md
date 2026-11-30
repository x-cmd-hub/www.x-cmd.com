---
url: /de/mod/env/cookbook-1.md
---

# x env (1) - Software-Tools interaktiv suchen und installieren

## Software-Tools interaktiv suchen und installieren

Das Modul `x env` ist eine Entwicklungsumgebung und ein Werkzeug zur Verwaltung von Abhängigkeiten, aufgebaut auf dem `x-cmd pkg` System. Es kann `500+` Software-Tools installieren und verwalten, ohne dass `root`-Rechte nötig sind.

Führe den folgenden Befehl aus, um die interaktive APP zu öffnen und bequem nach benötigten Tools und Abhängigkeiten zu suchen und sie zu installieren.

```sh
x env
```

<!-- [image] Interaktive APP von x env -->
![x env --app 1](/de/image/mod/env.1_1.webp)
<!-- [image] Schnellaktionsmenü für den nächsten Schritt von x env -->
![x env --app 2](/de/image/mod/env.1_2.webp)

- In der interaktiven APP:
    - **Linke Spalte**: Zeigt die Kategorien der Software-Tools und die Paketnamen, etwa `lang/python`, `lang-js-ts/node`, `data-line/fzf` usw.
    - **Mittlere Spalte**: Zeigt die verfügbaren Versionen des gewählten Software-Tools und hilft dir, die passende Version für die Installation auszuwählen.
    - **Rechte Spalte**: Liefert relevante Informationen zur Software, etwa eine kurze Einführung, den Link zur offiziellen Website, die Open-Source-Lizenz usw., damit du die Details schnell erfassst.
    - Nach der Auswahl der Software und dem Drücken der Eingabetaste gibt es ein Schnellaktionsmenü für den nächsten Schritt, etwa die Software zu installieren und zu nutzen.


## Bestimmte Software-Tools installieren und nutzen

Mit dem Befehl `x env use` installierst du Software in die globale Umgebung. Ob du das Terminal neu startest oder eine neue Sitzung öffnest, die Software bleibt aktiviert und ist jederzeit bequem erreichbar.

Wenn du eine bestimmte Version brauchst, kannst du die Versionsnummer im Befehl angeben. Am Beispiel `python`:

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] Installationsablauf von x env use python -->
![x env use](/de/image/mod/env.1_3.webp)

## Bestimmte Software-Tools aus der globalen Umgebung entfernen

Wenn du die Nutzung einer bestimmten Software in der globalen Umgebung aufheben willst, nutzt du den Befehl `x env unuse`. Um `python` etwa aus der globalen Umgebung zu entfernen:

```sh
x env unuse python
```

<!-- [image] Ausgabe des Befehls x env unuse python -->
![x env unuse](/de/image/mod/env.1_4.webp)

## Bestimmte Software-Tools nur in der aktuellen Umgebung installieren und nutzen

Manchmal möchtest du neue Software oder neue Versionen ausprobieren, ohne die Konfiguration der globalen Umgebung zu beeinflussen.

Zum Beispiel `fzf` und `node` in der Version `v23.9.0` ausprobieren:

```sh
x env try fzf node=v23.9.0
```

<!-- [image] Installations- und Nutzungsablauf des Befehls x env try -->
![x env try](/de/image/mod/env.1_5.webp)

Auf diesem Weg installierte Software oder Versionen gelten nur in der aktuellen Sitzung. Nach dem Schließen des Terminals oder dem Verlassen der aktuellen Sitzung werden sie automatisch entfernt – sehr gut geeignet für Entwicklungstests oder vorübergehende Aufgaben.

---
[Mehr] Mehr zum Modul env erfährst du auf der offiziellen Website von x-cmd – x-cmd.com/mod/env
