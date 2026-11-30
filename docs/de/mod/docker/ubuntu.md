---
url: /de/mod/docker/ubuntu.md
---
# x docker ubuntu

Anwendungssandbox auf Basis von Ubuntu


::: tip
Diese Funktion befindet sich in einer experimentellen Testphase. Sie ist möglicherweise nicht stabil und kann in zukünftigen Versionen signifikant geändert werden.
:::


## Beispiele

typeinc ausführen, um Tippgeschwindigkeit und Genauigkeit zu testen

```sh
xd ubu typeinc
```

Das offizielle gemini-cli-Werkzeug von Google verwenden, um über die Kommandozeile mit dem Gemini-Modell zu interagieren

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

ASN- und Routing-Informationen für bing.com nachschlagen

```sh
xd ubu asn -n bing.com
```

Registrierungsstatus und Verfügbarkeit mehrerer Domains analysieren

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

firework ausführen, um schöne Feuerwerke im Terminal zu genießen (verwendet cargo im Container, um Quellcode aus dem firework-rs-Projekt zu holen und zu bauen)

```sh
xd ubu cargo/firework-rs:firework
```

ASCII-Zeicheninformationen im YAML-Format an yq zur Verarbeitung weiterleiten

```sh
x ascii --yml | xd ubu yq
```

## Verwendung

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Von "x docker ubuntu" erstellte Images verwalten (Images mit dem Präfix xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | Von "x docker ubuntu" erstellte Container anzeigen (Container mit dem Präfix xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut |


### x docker ubuntu image

Von "x docker ubuntu" erstellte Images verwalten (Images mit dem Präfix xub-)


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | Images auflisten |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker ubuntu image ls

Images auflisten


- **Verwendung**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker ubuntu image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker ubuntu image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

Von "x docker ubuntu" erstellte Container anzeigen (Container mit dem Präfix xub-)


- **Verwendung**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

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
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker ubuntu fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut


- **Verwendung**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |
