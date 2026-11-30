---
url: /de/mod/pkg/add.md
---
# x pkg add

Das angegebene Paket installieren und bereitstellen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | Das angegebene, bereits kompilierte und gepackte Paket herunterladen und migrieren |


### x pkg add --prebuild

Das angegebene, bereits kompilierte und gepackte Paket herunterladen und migrieren


- **Verwendung**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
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
