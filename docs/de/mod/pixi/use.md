---
url: /de/mod/pixi/use.md
---
# x pixi use

Verwaltung von Softwarepaketen in der Benutzerumgebung. Standardmäßig entspricht dies dem Ausführen von `x pixi use add <pkg> [pkg...]` oder `pixi global install <pkg> [pkg...]`.

## Beispiele

Installation von jq in der Benutzerumgebung. Entspricht `pixi global install jq`

```sh
x pixi use jq
```

Installation der fish-Shell und jq in der Benutzerumgebung. Entspricht `pixi global install fish jq`

```sh
x pixi use fish jq
```

Deinstallation des Softwarepakets in der Benutzerumgebung. Dies entspricht dem Ausführen des Befehls `pixi global uninstall`

```sh
x pixi use rm jq
```

## Verwendung

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Installation des Pakets in der Benutzerumgebung. Entspricht `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | Listet alle in der Benutzerumgebung installierten Pixi-Pakete auf. Entspricht `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Deinstallation des Softwarepakets in der Benutzerumgebung. Dies entspricht dem Ausführen des Befehls `pixi global uninstall` |


### x pixi use add

Installation des Pakets in der Benutzerumgebung. Entspricht `pixi global install`.


- **Verwendung**:

```sh
x pixi use add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |


### x pixi use ls

Listet alle in der Benutzerumgebung installierten Pixi-Pakete auf. Entspricht `pixi global ls`.


- **Verwendung**:

```sh
x pixi use ls
```

### x pixi use rm

Deinstallation des Softwarepakets in der Benutzerumgebung. Dies entspricht dem Ausführen des Befehls `pixi global uninstall`


- **Verwendung**:

```sh
x pixi use rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |
