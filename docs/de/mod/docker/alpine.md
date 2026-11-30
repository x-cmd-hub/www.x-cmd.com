---
url: /de/mod/docker/alpine.md
---
# x docker alpine

Anwendungssandbox auf Basis von Alpine


::: info Hauptziele:
- Schnelle Anwendungsausführung: Um schnell nahezu 30.000 Anwendungen aus dem Alpine-apk-Paketmanager sowie eine Vielzahl von Anwendungen aus Ökosystemen wie Go, Rust, Node/Deno/Bun und pip auszuführen. Der erste Lauf erstellt bei Bedarf ein lokales Image, während nachfolgende Läufe den Cache verwenden, was die Effizienz steigert.
- Anwendungs-Sandbox: Um eine isolierte Laufzeitumgebung bereitzustellen, die die Sicherheit der Anwendungen gewährleistet und Auswirkungen auf das Hostsystem verhindert.



Zukunftspläne:
- Anpassung an Container-Laufzeiten wie Podman
- Integration von Werkzeugen wie x-cmd, pixi, adsf und pkgx auf geeignete Weise, um den Funktionsumfang zu erweitern
:::

::: tip
Diese Funktion befindet sich in einer experimentellen Testphase. Sie kann instabil sein und in zukünftigen Versionen erheblich geändert werden.
:::


## Beispiele

Typeinc ausführen, um Tippsgeschwindigkeit und Genauigkeit zu testen

```sh
xd alp typeinc
```

Verwenden Sie Googles offizielles gemini-cli-Tool, um über die Kommandozeile mit dem Gemini-Modell zu interagieren

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

ASN- und Routing-Informationen für bing.com abrufen

```sh
xd alp asn -n bing.com
```

Registrierungsstatus und Verfügbarkeit mehrerer Domains analysieren

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

firework ausführen, um im Terminal schönes Feuerwerk zu genießen (verwendet cargo im Container, um den Quellcode aus dem firework-rs-Projekt zu holen und zu bauen)

```sh
xd alp cargo/firework-rs:firework
```

ASCII-Zeicheninformationen im YAML-Format an yq zur Verarbeitung weiterleiten

```sh
x ascii --yml | xd alp yq
```

## Verwendung

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Verwalten von Bildern, die mit "x docker alpine" erstellt wurden (Präfix xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | Von "x docker alpine" erstellte Container anzeigen (Präfix xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf für den schnellen Zugriff auf Container und Bilder |
| [x docker alpine snap](#x-docker-alpine-snap) | Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut |


### x docker alpine image

Verwalten von Bildern, die mit "x docker alpine" erstellt wurden (Präfix xal-)


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | Images auflisten |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker alpine image id](#x-docker-alpine-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker alpine image ls

Images auflisten


- **Verwendung**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker alpine image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker alpine image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

Von "x docker alpine" erstellte Container anzeigen (Präfix xal-)


- **Verwendung**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf für den schnellen Zugriff auf Container und Bilder



::: tip
- ctrl-w: Zeilenumbruch der Vorschau umschalten
- ctrl-r: Vorscha Größe ändern oder ausblenden
- ctrl-s/tab: Ansicht wechseln (Images/Container)
- enter: Aktionsmenü öffnen
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker alpine fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut


- **Verwendung**:

```sh
x docker alpine|alp snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |
