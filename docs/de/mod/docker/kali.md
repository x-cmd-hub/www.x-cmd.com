---
url: /de/mod/docker/kali.md
---
# x docker kali

Anwendungssandbox auf Basis von Kali


::: tip
Diese Funktion befindet sich in einer experimentellen Testphase. Sie ist möglicherweise nicht stabil und kann in zukünftigen Versionen signifikant geändert werden.
:::


## Beispiele

typeinc ausführen, um Tippgeschwindigkeit und Genauigkeit zu testen

```sh
xd kal typeinc
```

Das offizielle gemini-cli-Werkzeug von Google verwenden, um über die Kommandozeile mit dem Gemini-Modell zu interagieren

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

ASN- und Routing-Informationen für bing.com nachschlagen

```sh
xd kal asn -n bing.com
```

Registrierungsstatus und Verfügbarkeit mehrerer Domains analysieren

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

firework ausführen, um schöne Feuerwerke im Terminal zu genießen (verwendet cargo im Container, um Quellcode aus dem firework-rs-Projekt zu holen und zu bauen)

```sh
xd kal cargo/firework-rs:firework
```

ASCII-Zeicheninformationen im YAML-Format an yq zur Verarbeitung weiterleiten

```sh
x ascii --yml | xd kal yq
```

## Verwendung

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Von "x docker kali" erstellte Images verwalten (Images mit dem Präfix xka-) |
| [x docker kali ps](#x-docker-kali-ps) | Von "x docker kali" erstellte Container anzeigen (Container mit dem Präfix xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht |
| [x docker kali snap](#x-docker-kali-snap) | Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut |


### x docker kali image

Von "x docker kali" erstellte Images verwalten (Images mit dem Präfix xka-)


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | Images auflisten |
| [x docker kali image exist](#x-docker-kali-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker kali image id](#x-docker-kali-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker kali image ls

Images auflisten


- **Verwendung**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker kali image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker kali|kal image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker kali image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

Von "x docker kali" erstellte Container anzeigen (Container mit dem Präfix xka-)


- **Verwendung**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker kali fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Das angegebene Paket ausführen. Ist das Image lokal nicht vorhanden, wird es automatisch gebaut


- **Verwendung**:

```sh
x docker kali|kal snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verfügbare Befehle der Software |
