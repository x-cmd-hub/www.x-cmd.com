---
url: /de/mod/lsio.md
---
# x lsio

LinuxServer.io ist ein Community-Projekt, das sich auf die Bereitstellung hochwertiger Docker-Container-Images konzentriert. Die angebotenen Images decken eine Vielzahl gängiger Serveranwendungen und Werkzeuge ab, etwa nginx, ffmpeg und mehr.

Dieses Modul soll Nutzern helfen, die von LinuxServer.io bereitgestellten Images besser zu nutzen.

## Beispiele

Alle vom linuxserver.io-Team bereitgestellten Docker-Images auflisten.

```sh
x lsio ls
```

Die README.md des Images linuxserver/code-server abrufen.

```sh
x lsio readme code-server
```

Eine Compose-Vorlagendatei für die Konfiguration des Images linuxserver/nginx erzeugen.

```sh
x lsio init nginx
```

KI-Chat anhand des Inhalts der README.md-Datei des Images linuxserver/ffmpeg aktivieren.

```sh
x lsio chat ffmpeg
```

Die Website linuxserver.io nach dem angegebenen Inhalt durchsuchen

```sh
x lsio : ffmpeg
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x lsio ls](/de/mod/lsio/ls.md) | Alle von linuxserver.io bereitgestellten Docker-Images auflisten |
| [x lsio readme](/de/mod/lsio/readme.md) | Die README.md des angegebenen linuxserver-Docker-Images abrufen |
| [x lsio init](/de/mod/lsio/init.md) | Eine Compose-Vorlagendatei zum Erstellen eines Konfigurations-Images erzeugen |
| [x lsio chat](/de/mod/lsio/chat.md) | KI-Chat anhand des Inhalts der README.md-Datei des Images starten |
| [x lsio ddgo](/de/mod/lsio/ddgo.md) | Die Website linuxserver.io nach dem angegebenen Inhalt durchsuchen |
