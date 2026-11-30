---
url: /de/mod/pkg/path.md
---
# x pkg path

Das pkg-Paket aktivieren, indem sein bin-Verzeichnis dem PATH der aktuellen Umgebung hinzugefügt wird, was nur in der aktuellen Shell-Sitzung wirkt

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Das angegebene pkg-Paket in der aktuellen Umgebung registrieren |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Das angegebene pkg-Paket aus der aktuellen Umgebung deregistrieren |
| [x pkg path add](#x-pkg-path-add) | Das angegebene pkg-Paket in der aktuellen Umgebung registrieren |
| [x pkg path rm](#x-pkg-path-rm) | Das angegebene pkg-Paket aus der aktuellen Umgebung deregistrieren |


### x pkg path --activate

Das angegebene pkg-Paket in der aktuellen Umgebung registrieren


- **Verwendung**:

```sh
x pkg path --activate [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


### x pkg path --deactivate

Das angegebene pkg-Paket aus der aktuellen Umgebung deregistrieren


- **Verwendung**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


### x pkg path add

Das angegebene pkg-Paket in der aktuellen Umgebung registrieren


- **Verwendung**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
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


### x pkg path rm

Das angegebene pkg-Paket aus der aktuellen Umgebung deregistrieren


- **Verwendung**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
