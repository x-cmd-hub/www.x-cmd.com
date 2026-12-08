---
url: /pl/mod/install/--withtool.md
---
# x install --withtool

Instaluj za pomocą wskazanego menedżera pakietów


::: tip Domyślnie wyszukiwane są zarejestrowane metody instalacji. Użyj --direct, aby je pominąć i wywołać menedżera pakietów bezpośrednio:
x install --withtool brew bun — wyszukaj zarejestrowaną metodę brew dla bun

x install --withtool brew --direct bun — zainstaluj bun bezpośrednio przez brew
:::


## Przykłady

Zainstaluj vim i bun za pomocą brew

```sh
x install --withtool brew vim bun
```

Wypisz polecenia instalacji vim i bun przez brew bez wykonywania

```sh
x install --withtool brew --printcmd vim bun
```

Zainstaluj bun bezpośrednio przez brew (pomiń zarejestrowane metody)

```sh
x install --withtool brew --direct bun
```

## Użycie

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa menedżera pakietów (brew, apt, npm, pip, go, cargo, pixi, pkgx itd.) |
| `#2` | Nazwa(y) oprogramowania do instalacji |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--direct` | Pomiń zarejestrowane metody i użyj bezpośrednio menedżera pakietów |
| `--printcmd` | Wypisz polecenie instalacji dla wskazanego narzędzia bez wykonywania |
