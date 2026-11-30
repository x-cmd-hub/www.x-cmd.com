---
url: /de/mod/osv/sarif.md
---
# x osv sarif

Mit osv-scanner systemweit installierte Pakete oder die Abhängigkeiten lokaler Projekte scannen und einen einheitlichen SARIF-Bericht erzeugen

## Beispiele

Mit apt installierte Pakete scannen und einen einheitlichen SARIF-Bericht erzeugen

```sh
x osv sarif dpkg
```

Die Abhängigkeiten der npm-Projekte im angegebenen Verzeichnis scannen und einen einheitlichen SARIF-Bericht erzeugen

```sh
x osv sarif npm project/dir/
```

Die Abhängigkeiten der pip-Projekte im angegebenen Verzeichnis scannen und einen einheitlichen SARIF-Bericht im JSON-Format erzeugen

```sh
x osv sarif pip project/dir/ --json
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | Automatisch System- und Projekt-Schwachstellen scannen (derzeit werden nur pip- und npm-Projekte automatisch unterstützt) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | dpkg-Pakete scannen |
| [x osv sarif apk](#x-osv-sarif-apk) | apk-Pakete scannen |
| [x osv sarif docker](#x-osv-sarif-docker) | Docker-Images scannen |
| [x osv sarif pip](#x-osv-sarif-pip) | pip-Projekte scannen |
| [x osv sarif npm](#x-osv-sarif-npm) | npm-Projekte scannen |


### x osv sarif auto

Automatisch System- und Projekt-Schwachstellen scannen (derzeit werden nur pip- und npm-Projekte automatisch unterstützt)


- **Verwendung**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

dpkg-Pakete scannen


- **Verwendung**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

apk-Pakete scannen


- **Verwendung**:

```sh
x osv sarif apk
```

### x osv sarif docker

Docker-Images scannen


- **Verwendung**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Docker-Imagename |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Alle Docker-Images scannen |


### x osv sarif pip

pip-Projekte scannen


- **Verwendung**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Projektpfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | In YAML-Format ausgeben |
| `--json` | In JSON-Format ausgeben |
| `--csv` | In CSV-Format ausgeben |


### x osv sarif npm

npm-Projekte scannen


- **Verwendung**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Projektpfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | In YAML-Format ausgeben |
| `--json` | In JSON-Format ausgeben |
| `--csv` | In CSV-Format ausgeben |
