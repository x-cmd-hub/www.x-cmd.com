---
url: /de/mod/abox/start.md
---
# x abox start

Einen neuen abox-Container starten


::: tip Wird kein Containername angegeben, wird standardmäßig "abox-0" verwendet.
Bei --pass oder --key muss --port angegeben werden.
:::


## Beispiele

Container mit SSH-Public-Key und Port-Mapping starten

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Standard-Container entfernen

```sh
x abox rm
```

Standard-Container starten (ohne SSH)

```sh
x abox start
```

Container mit zufälligem Passwort starten und eine SSH-Verbindung herstellen (Passwort siehe Startausgabe)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Container mybox mit SSH-Public-Key starten und mit dem zugehörigen privaten Schlüssel verbinden

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Container mit Freigabe des Host-Docker starten (docker-Befehle funktionieren direkt im Container)

```sh
x abox start --dind
```

## Verwendung

```sh
x abox start [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--key` |  | Pfad zur SSH-Public-Key-Datei (benötigt --port) |
| `--pass` |  | SSH-Passwort (benötigt --port, mit "-" wird ein Zufallspasswort erzeugt) |
| `--port`, `-p` |  | SSH-Port-Mapping (Host-Port) |
| `--name`, `-n` |  | Containername |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--dind` | Docker-Socket des Hosts einbinden, damit Docker des Hosts im Container nutzbar ist (wie x docker run --dind) |
