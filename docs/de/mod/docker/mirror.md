---
url: /de/mod/docker/mirror.md
---
# x docker mirror

Den Standardmirror konfigurieren und Images entweder aus dieser Quelle oder einer angegebenen Quelle abrufen

## Beispiele

"docker.m.daocloud.io" als Standardmirror zum Abrufen von Images festlegen

```sh
x docker mirror set "docker.m.daocloud.io"
```

Das Image aus dem Standardmirror abrufen

```sh
x docker mirror pull hello-world
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Eine Methode bereitstellen, um Images von der Imagequelle herunterzuladen, ohne den Docker-Daemon zu ändern. |
| [x docker mirror set](#x-docker-mirror-set) | Standardspiegel für das Pullen von Images festlegen |
| [x docker mirror unset](#x-docker-mirror-unset) | Spiegel zurücksetzen |
| [x docker mirror get](#x-docker-mirror-get) | Aktuell eingestellten Standardspiegel abrufen |


### x docker mirror pull

Eine Methode bereitstellen, um Images von der Imagequelle herunterzuladen, ohne den Docker-Daemon zu ändern.



::: info Prinzip: Lade zuerst das Image von einer Spiegel-Site herunter und ändere dann das Tag (zum Beispiel codeberg.org/x-cmd/alpine:latest herunterladen und anschließend in alpine:latest ändern).
Wenn du den Docker-Proxy und die Imagequelle ändern musst, kannst du `x docker daemon proxy` oder `x docker daemon mirror` verwenden.
:::


- **Beispiele**:

Ruft das Image kali-rolling:latest aus codeberg.org/x-cmd ab

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Setzt den Docker-Spiegel auf https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Setzt "docker.m.daocloud.io" als Standardspiegel für `x docker mirror pull`; diese Einstellung wirkt nur auf `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Verwendung**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Image-Pfad |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | Mirror-URL |


### x docker mirror set

Standardspiegel für das Pullen von Images festlegen


- **Verwendung**:

```sh
x docker mirror set
```

### x docker mirror unset

Spiegel zurücksetzen


- **Verwendung**:

```sh
x docker mirror unset
```

### x docker mirror get

Aktuell eingestellten Standardspiegel abrufen


- **Verwendung**:

```sh
x docker mirror get
```