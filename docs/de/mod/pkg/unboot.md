---
url: /de/mod/pkg/unboot.md
---
# x pkg unboot

Die vom pkg-Modul für das Paket gesetzten Umgebungsvariablen löschen

## Beispiele

Die vom pkg-Modul für node gesetzten Umgebungsvariablen löschen

```sh
x pkg unboot node
```

## Verwendung

```sh
x pkg unboot [OPTIONS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |
| `#2` | Paketversion, wenn nicht angegeben, wird die Standardversion verwendet |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |
