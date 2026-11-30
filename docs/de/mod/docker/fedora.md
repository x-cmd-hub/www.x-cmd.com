---
url: /de/mod/docker/fedora.md
---
# x docker fedora

Anwendungssandbox auf Basis von Fedora


::: tip
Diese Funktion befindet sich in einer experimentellen Testphase. Sie ist möglicherweise nicht stabil und kann in zukünftigen Versionen signifikant geändert werden.
:::


## Beispiele

typeinc ausführen, um Tippgeschwindigkeit und Genauigkeit zu testen

```sh
xd fed typeinc
```

Das offizielle gemini-cli-Werkzeug von Google verwenden, um über die Kommandozeile mit dem Gemini-Modell zu interagieren

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

ASN- und Routing-Informationen für bing.com nachschlagen

```sh
xd fed asn -n bing.com
```

Registrierungsstatus und Verfügbarkeit mehrerer Domains analysieren

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

firework ausführen, um schöne Feuerwerke im Terminal zu genießen (verwendet cargo im Container, um Quellcode aus dem firework-rs-Projekt zu holen und zu bauen)

```sh
xd fed cargo/firework-rs:firework
```

ASCII-Zeicheninformationen im YAML-Format an yq zur Verarbeitung weiterleiten

```sh
x ascii --yml | xd fed yq
```

## Verwendung

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Von "x docker fedora" erstellte Images verwalten (Images mit dem Präfix xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | Von "x docker fedora" erstellte Container anzeigen (Container mit dem Präfix xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht |
| [x docker fedora snap](#x-docker-fedora-snap) | Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut |


### x docker fedora image

Von "x docker fedora" erstellte Images verwalten (Images mit dem Präfix xfe-)


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | Images auflisten |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker fedora image id](#x-docker-fedora-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker fedora image ls

Images auflisten


- **Verwendung**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker fedora image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker fedora image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

Von "x docker fedora" erstellte Container anzeigen (Container mit dem Präfix xfe-)


- **Verwendung**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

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
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker fedora fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut


- **Verwendung**:

```sh
x docker fedora|fed snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |
