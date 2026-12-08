---
url: /pl/mod/pixi/use.md
---
# x pixi use

Zarządzanie pakietami oprogramowania w środowisku użytkownika. Domyślnie jest równoważne uruchomieniu `x pixi use add <pkg> [pkg...]` lub `pixi global install <pkg> [pkg...]`.

## Przykłady

Instalowanie jq w środowisku użytkownika. Równoważne `pixi global install jq`

```sh
x pixi use jq
```

Instalowanie powłoki fish i jq w środowisku użytkownika. Równoważne `pixi global install fish jq`

```sh
x pixi use fish jq
```

Odinstalowanie pakietu oprogramowania w środowisku użytkownika. Jest to takie samo jak uruchomienie polecenia `pixi global uninstall`

```sh
x pixi use rm jq
```

## Użycie

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Instalowanie pakietu w środowisku użytkownika. Równoważne `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | Wypisuje wszystkie pakiety Pixi zainstalowane w środowisku użytkownika. Równoważne `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Odinstalowanie pakietu oprogramowania w środowisku użytkownika. Jest to takie samo jak uruchomienie polecenia `pixi global uninstall` |


### x pixi use add

Instalowanie pakietu w środowisku użytkownika. Równoważne `pixi global install`.


- **Użycie**:

```sh
x pixi use add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |


### x pixi use ls

Wypisuje wszystkie pakiety Pixi zainstalowane w środowisku użytkownika. Równoważne `pixi global ls`.


- **Użycie**:

```sh
x pixi use ls
```

### x pixi use rm

Odinstalowanie pakietu oprogramowania w środowisku użytkownika. Jest to takie samo jak uruchomienie polecenia `pixi global uninstall`


- **Użycie**:

```sh
x pixi use rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |
