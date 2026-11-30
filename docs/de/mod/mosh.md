---
url: /de/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) ist eine interaktive SSH-Alternative, die Roaming, unterbrochene Verbindungen, intelligente lokale Echo-Eingabe und Zeilenbearbeitung unterstützt.

Dieses Modul bevorzugt den lokalen mosh-Befehl. Falls dieser nicht verfügbar ist, wird er über pixi heruntergeladen und ausgeführt – ohne Installation und ohne Auswirkung auf Ihre Umgebung oder Systemabhängigkeiten (Windows wird noch nicht unterstützt).

Weitere Informationen zu pixi finden Sie unter https://prefix.dev/ oder führen Sie `pixi --help` aus.

## Beispiele

Mit einem entfernten Server verbinden

```sh
x mosh root@192.168.1.134
```

Mosh UDP-Port 80 auswählen

```sh
x mosh -p 80 root@192.168.1.134
```

Mit dem Port 2222 mit einem entfernten Server verbinden

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Äquivalent zum Befehl 'mosh -h'

```sh
x mosh -- -h
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mosh --](/de/mod/mosh/--.md) | Den Befehl 'mosh' direkt ausführen |
