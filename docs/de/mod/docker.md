---
url: /de/mod/docker.md
---
# x docker

Ein auf x-cmd basierender Wrapper für native Docker-Befehle, der interaktive Oberflächen und Kurzbefehle bietet, um die Container- und Image-Verwaltung zu vereinfachen und die Arbeitsabläufe von Entwicklern und DevOps zu verbessern.


::: tip
Die interaktive Umgebung hat standardmäßig den Alias `alias xd='x docker'` gesetzt
:::


## Beispiele

Das Ubuntu-Image aus ECR abrufen

```sh
x docker ecpull ubuntu
```

Einen neuen Container starten und x-cmd installieren; die rc-Datei wird jedoch nicht geändert, x-cmd wird standardmäßig nicht gestartet, Sie müssen `x-cmd` manuell ausführen

```sh
x docker run -x [OPTIONS] <IMAGE>
```

x-cmd in einem laufenden Container installieren und den Befehl ausführen; dabei wird versucht, die rc-Datei zu ändern

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht

```sh
xd fz
```

Das Alpine-Image aus ECR abrufen

```sh
x docker ecpull alpine
```

Typeinc ausführen, um Tipptempo und Genauigkeit zu testen

```sh
xd alp typeinc
```

ASN- und Routing-Informationen für bing.com abrufen

```sh
xd alp asn -n bing.com
```

Die ASCII-Ausgabe als YAML-Stream an yq im Container weiterleiten

```sh
x ascii --yml | xd alp yq
```

## Verwendung

```sh
x docker [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert den Unterbefehl oder die Optionen von `docker` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker lz](/de/mod/docker/lz.md) | Docker-Container, Images, Netzwerke und mehr über die lazydocker-TUI verwalten |
| [x docker fz](/de/mod/docker/fz.md) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht |
| [x docker alpine](/de/mod/docker/alpine.md) | Anwendungssandbox auf Basis von Alpine |
| [x docker ubuntu](/de/mod/docker/ubuntu.md) | Anwendungssandbox auf Basis von Ubuntu |
| [x docker kali](/de/mod/docker/kali.md) | Anwendungssandbox auf Basis von Kali |
| [x docker debian](/de/mod/docker/debian.md) | Anwendungssandbox auf Basis von Debian |
| [x docker fedora](/de/mod/docker/fedora.md) | Anwendungssandbox auf Basis von Fedora |
| [x docker daemon](/de/mod/docker/daemon.md) | Verwaltet den Docker-Daemon und ermöglicht die Konfiguration von Proxies, Registry-Quellen und Neustarts. |
| [x docker mirror](/de/mod/docker/mirror.md) | Den Standardmirror konfigurieren und Images entweder aus dieser Quelle oder einer angegebenen Quelle abrufen |
| [x docker setup](/de/mod/docker/setup.md) | x-cmd in einen Docker-Container injizieren |
| [x docker refit](/de/mod/docker/refit.md) | Das angegebene Docker-Image neu bauen |
| [x docker snap](/de/mod/docker/snap.md) | Das angegebene Paket ausführen. Ist das Image lokal nicht verfügbar, wird es automatisch gebaut |
| [x docker snapx](/de/mod/docker/snapx.md) | Interaktiv in einen angegebenen Container wechseln und einen Befehl ausführen. |
| [x docker image](/de/mod/docker/image.md) | Images verwalten |
| [x docker images](/de/mod/docker/images.md) | Images auflisten |
| [x docker ecpull](/de/mod/docker/ecpull.md) | Docker-Basis-Images aus Amazon ECR abrufen |
| [x docker container](/de/mod/docker/container.md) | Container verwalten |
| [x docker ps](/de/mod/docker/ps.md) | Container auflisten |
| [x docker run](/de/mod/docker/run.md) | Einen neuen Container aus einem Image erstellen und ausführen |
| [x docker exec](/de/mod/docker/exec.md) | Einen Befehl in einem laufenden Container ausführen |
| [x docker network](/de/mod/docker/network.md) | Netzwerke verwalten |
| [x docker info](/de/mod/docker/info.md) | Systemweite Informationen anzeigen |
| [x docker init](/de/mod/docker/init.md) | Docker-Modul-Konfiguration über interaktive Abfragen initialisieren |
| [x docker cfg](/de/mod/docker/cfg.md) | Konfigurationsdateien und Einstellungen des Docker-Moduls verwalten |
| [x docker cur](/de/mod/docker/cur.md) | Standardwerte für die aktuelle Docker-Sitzung verwalten |
