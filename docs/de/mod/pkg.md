---
url: /de/mod/pkg.md
---
# x pkg

Verwalte alle über x installierten Pakete, darunter Software, Plugins und Sprachen. Unterstützt Suchen, Installieren, Verknüpfen, Bootstrapping von Umgebungsvariablen und Speicherbereinigung.

## Beispiele

Die Standardversion von node installieren und bereitstellen

```sh
x pkg add node
```

Alle herunterladbaren Versionen von java auflisten

```sh
x pkg ls -a node
```

Die Shim-Ausführungsdateien von node v20.11.1 per Symbolverknüpfung in das gemeinsame bin-Verzeichnis von pkg legen, um node global zu aktivieren

```sh
x pkg link node v20.11.1
```

Das angegebene pkg-Paket löschen

```sh
x pkg gc node
```

Die pkg-Softwareinformationen aktualisieren

```sh
x pkg update
```

Den sociality-Wert der Standardversion von node abrufen

```sh
x pkg sociality get node
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg try](/de/mod/pkg/try.md) | Das angegebene Paket zum Ausprobieren in der Umgebung der aktuellen Shell-Sitzung festlegen |
| [x pkg untry](/de/mod/pkg/untry.md) | Das Paket abbrechen, das in der Shell-Sitzungsumgebung ausprobiert wird |
| [x pkg use](/de/mod/pkg/use.md) | Das angegebene Paket für die globale Umgebung festlegen |
| [x pkg unuse](/de/mod/pkg/unuse.md) | Die Umgebung entfernen, in der das angegebene Paket per use link verknüpft ist |
| [x pkg upgrade](/de/mod/pkg/upgrade.md) | Die Version des im globalen Umfeld verwendeten Pakets aktualisieren, standardmäßig auf die Version 'default' |
| [x pkg add](/de/mod/pkg/add.md) | Das angegebene Paket installieren und bereitstellen |
| [x pkg sociality](/de/mod/pkg/sociality.md) | Umgebungskonfigurationsmodus (sociality) für das angegebene pkg-Paket festlegen |
| [x pkg link](/de/mod/pkg/link.md) | Das pkg-Paket global aktivieren, indem seine Shim-Ausführungsdateien per Symbolverknüpfung in das gemeinsame bin-Verzeichnis von pkg gelegt werden, das bereits im globalen PATH steht |
| [x pkg path](/de/mod/pkg/path.md) | Das pkg-Paket aktivieren, indem sein bin-Verzeichnis dem PATH der aktuellen Umgebung hinzugefügt wird, was nur in der aktuellen Shell-Sitzung wirkt |
| [x pkg boot](/de/mod/pkg/boot.md) | Erforderliche Umgebungsvariablen für das Paket einrichten, etwa JAVA_HOME für java |
| [x pkg unboot](/de/mod/pkg/unboot.md) | Die vom pkg-Modul für das Paket gesetzten Umgebungsvariablen löschen |
| [x pkg gc](/de/mod/pkg/gc.md) | pkg-Pakete nach Möglichkeit wiederverwerten |
| [x pkg update](/de/mod/pkg/update.md) | Die Metadaten-Konfigurationsdateien aller pkg-Pakete aktualisieren |
| [x pkg info](/de/mod/pkg/info.md) | Paketinformationen für pkg anzeigen |
| [x pkg which](/de/mod/pkg/which.md) | Pfad der Binärdatei anzeigen |
| [x pkg default_version](/de/mod/pkg/default_version.md) | Standardversion eines Pakets suchen |
| [x pkg ls](/de/mod/pkg/ls.md) | Alle heruntergeladenen Software auflisten |
| [x pkg ll](/de/mod/pkg/ll.md) | Alle in den Metadaten verfügbaren Pakete auflisten |
| [x pkg xbin](/de/mod/pkg/xbin.md) | Wrapper-Funktionen für Pakete erzeugen und deren bin-Pfade anzeigen |
