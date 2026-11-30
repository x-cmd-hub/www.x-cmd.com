---
url: /de/mod/pkg/upgrade.md
---
# x pkg upgrade

Die Version des im globalen Umfeld verwendeten Pakets aktualisieren, standardmäßig auf die Version 'default'

## Beispiele

Alle im globalen Umfeld verwendeten Pakete auf die Standardversion aktualisieren

```sh
x pkg upgrade --all
```

Die im globalen Umfeld verwendeten Pakete jq, yq und fzf auf die Standardversion aktualisieren

```sh
x pkg upgrade jq yq fzf
```

## Verwendung

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Paket und seine Version, Format: &lt;Paketname&gt;[=&lt;Version_zu_Aktualisieren&gt;] |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--sphere` |  | sphere-Bezeichner, Standard X |
| `--sphereroot` |  | sphere-Stammverzeichnis, Standard $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | Das System und die CPU-Architektur, die das Paket abbildet, im Format &lt;os&gt;/&lt;arch&gt;, z. B. linux/x64. Wenn nicht angegeben, wird das System und die CPU-Architektur der aktuellen Umgebung verwendet. |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Aktualisiert die Versionen aller Pakete in der globalen Umgebung |


### x pkg upgrade --all

Aktualisiert die Versionen aller Pakete in der globalen Umgebung


- **Verwendung**:

```sh
x pkg upgrade --all
```