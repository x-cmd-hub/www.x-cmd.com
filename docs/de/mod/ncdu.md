---
url: /de/mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) ist ein Diskusagesanalysator mit einer Benutzeroberfläche im Textmodus.

Dieses Modul bevorzugt den lokalen Befehl 'ncdu'. Ist er nicht vorhanden, lädt das Modul 'ncdu' über 'pkg' herunter, führt es direkt ohne Installation aus und verändert weder Ihre Umgebung noch Ihre Systemabhängigkeiten.

## Beispiele

'ncdu' verwenden, um die Plattennutzung des aktuellen Verzeichnisses anzuzeigen.

```sh
x ncdu
```

Entspricht dem Befehl 'ncdu -h'

```sh
x ncdu -- -h
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ncdu --](/de/mod/ncdu/--.md) | Den Befehl 'ncdu' direkt ausführen |
