---
url: /de/mod/pkg/try.md
---
# x pkg try

Das angegebene Paket zum Ausprobieren in der Umgebung der aktuellen Shell-Sitzung festlegen

## Beispiele

Die Standardversion von jq in der Sitzung der aktuellen Shell verwenden

```sh
x pkg try jq
```

Die Standardversion von bun und die Version 1.17.13 von go in der Sitzung der aktuellen Shell verwenden

```sh
x pkg try bun go=1.17.13
```

## Verwendung

```sh
x pkg try [OPTIONS] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | pkg-Anwendung und ihre Version, Format: &lt;Paketname&gt;=&lt;Versionsnummer&gt; |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |
