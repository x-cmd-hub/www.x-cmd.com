---
url: /de/mod/docker/debian.md
---
# x docker debian

Anwendungssandbox auf Basis von Debian


::: tip
Diese Funktion befindet sich in einer experimentellen Testphase. Sie ist möglicherweise nicht stabil und kann in zukünftigen Versionen signifikant geändert werden.
:::


## Beispiele

typeinc ausführen, um Tippgeschwindigkeit und Genauigkeit zu testen

```sh
xd deb typeinc
```

Das offizielle gemini-cli-Werkzeug von Google verwenden, um über die Kommandozeile mit dem Gemini-Modell zu interagieren

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

ASN- und Routing-Informationen für bing.com nachschlagen

```sh
xd deb asn -n bing.com
```

Registrierungsstatus und Verfügbarkeit mehrerer Domains analysieren

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

firework ausführen, um schöne Feuerwerke im Terminal zu genießen (verwendet cargo im Container, um Quellcode aus dem firework-rs-Projekt zu holen und zu bauen)

```sh
xd deb cargo/firework-rs:firework
```

ASCII-Zeicheninformationen im YAML-Format an yq zur Verarbeitung weiterleiten

```sh
x ascii --yml | xd deb yq
```

## Verwendung

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Von "x docker debian" erstellte Images verwalten (Images mit dem Präfix xde-) |
| [x docker debian ps](#x-docker-debian-ps) | Von "x docker debian" erstellte Container anzeigen (Container mit dem Präfix xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht |
| [x docker debian snap](#x-docker-debian-snap) | Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut |


### x docker debian image

Von "x docker debian" erstellte Images verwalten (Images mit dem Präfix xde-)


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | Images auflisten |
| [x docker debian image exist](#x-docker-debian-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker debian image id](#x-docker-debian-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker debian image ls

Images auflisten


- **Verwendung**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker debian image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker debian|deb image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker debian image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

Von "x docker debian" erstellte Container anzeigen (Container mit dem Präfix xde-)


- **Verwendung**:

```sh
x docker debian|deb ps
```

### x docker debian fz

Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht



::: tip
- ctrl-w: Zeilenumbruch der Vorschau umschalten
- ctrl-r: Vorscha Größe ändern oder ausblenden
- ctrl-s/tab: Ansicht wechseln (Images/Container)
- enter: Aktionsmenü öffnen
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker debian fz img](#x-docker-debian-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker debian fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut


- **Verwendung**:

```sh
x docker debian|deb snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |
