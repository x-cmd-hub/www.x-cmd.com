---
url: /de/mod/pkg/link.md
---
# x pkg link

Das pkg-Paket global aktivieren, indem seine Shim-Ausführungsdateien per Symbolverknüpfung in das gemeinsame bin-Verzeichnis von pkg gelegt werden, das bereits im globalen PATH steht

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Das angegebene pkg-Paket in der globalen Umgebung registrieren |
| [x pkg link rm](#x-pkg-link-rm) | Das angegebene pkg-Paket aus der globalen Umgebung deregistrieren |
| [x pkg link exist](#x-pkg-link-exist) | Prüfen, ob das angegebene pkg-Paket in der globalen Umgebung registriert ist |
| [x pkg link ls](#x-pkg-link-ls) | Die in der globalen Umgebung registrierten pkg-Pakete auflisten |


### x pkg link add

Das angegebene pkg-Paket in der globalen Umgebung registrieren


- **Verwendung**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |
| `#2` | Paketversion, wenn nicht angegeben, wird die Standardversion verwendet |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sociality` |  | Sociality für das angegebene pkg-Paket festlegen, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


### x pkg link rm

Das angegebene pkg-Paket aus der globalen Umgebung deregistrieren


- **Verwendung**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |
| `#2` | Paketversion, wenn nicht angegeben, wird die Standardversion verwendet |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


### x pkg link exist

Prüfen, ob das angegebene pkg-Paket in der globalen Umgebung registriert ist


- **Verwendung**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |
| `#2` | Paketversion, wenn nicht angegeben, wird die Standardversion verwendet |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


### x pkg link ls

Die in der globalen Umgebung registrierten pkg-Pakete auflisten


- **Verwendung**:

```sh
x pkg link ls [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |
