---
url: /de/mod/env/upgrade.md
---
# x env upgrade

Pakete in der Benutzerumgebung auf die Version 'default' aktualisieren. Unterstützt von `x pkg upgrade`.

## Beispiele

Alle in der Benutzerumgebung verwendeten Pakete auf die Standardversion aktualisieren

```sh
x env upgrade --all
```

Die in der Benutzerumgebung verwendeten Pakete jq, yq und fzf auf die Standardversion aktualisieren

```sh
x env upgrade jq yq fzf
```

## Verwendung

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env upgrade --all](#x-env-upgrade-all) | Aktualisiert die Versionen aller Pakete in der globalen Umgebung |


### x env upgrade --all

Aktualisiert die Versionen aller Pakete in der globalen Umgebung


- **Verwendung**:

```sh
x env upgrade --all
```