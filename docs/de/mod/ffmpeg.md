---
url: /de/mod/ffmpeg.md
---
# x ffmpeg

Dieses Modul verwendet bevorzugt den ffmpeg-Befehl aus der Umgebung.

Ist der Befehl ffmpeg in der aktuellen Umgebung nicht vorhanden, wird das Modul die Installation über das pixi-Modul schnell durchführen und ffmpeg so aufrufen, dass die aktuelle Umgebung nicht beeinträchtigt wird.

## Beispiele

Video vom mp4-Format in das avi-Format konvertieren

```sh
x ffmpeg -i test.mp4 test.avi
```

Den Ton eines Videos extrahieren und als MP3 speichern

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ffmpeg --](/de/mod/ffmpeg/--.md) | Den Befehl 'ffmpeg' direkt ausführen |
