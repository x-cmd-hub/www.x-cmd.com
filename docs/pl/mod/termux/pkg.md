---
url: /pl/mod/termux/pkg.md
---
# x termux pkg

Ulepszona wersja polecenia pkg w Termux.

## Przykłady

Interaktywnie wyszukaj i wybierz pakiety do instalacji, odpowiednik x termux pkg --fz

```sh
x termux pkg
```

Zainstaluj vim za pomocą termux pkg

```sh
x termux pkg install vim
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | Zarządzaj źródłami oprogramowania i przełączaj się między nimi; odpowiednik polecenia termux-change-repo |
| [x termux pkg snap](#x-termux-pkg-snap) | Automatycznie instaluje brakujące pakiety w Termux i wykonuje żądane polecenie. Przydatne do szybkiego używania poleceń bez ręcznej instalacji. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | Usuń wszystkie przestarzałe pakiety z pamięci podręcznej apt |
| [x termux pkg clean](#x-termux-pkg-clean) | Usuń wszystkie pakiety z pamięci podręcznej apt |
| [x termux pkg files](#x-termux-pkg-files) | Pokaż wszystkie pliki zainstalowane przez pakiety |
| [x termux pkg install](#x-termux-pkg-install) | Zainstaluj wskazane pakiety |
| [x termux pkg list-all](#x-termux-pkg-list-all) | Wypisz wszystkie pakiety dostępne w repozytoriach |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | Wypisz zainstalowane pakiety |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | Zainstaluj ponownie wskazane zainstalowane pakiety w najnowszej wersji |
| [x termux pkg search](#x-termux-pkg-search) | Szukaj pakietów według zapytania, na przykład według nazwy lub fragmentu opisu |
| [x termux pkg show](#x-termux-pkg-show) | Pokaż podstawowe metadane, takie jak zależności |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | Odinstaluj wskazane pakiety. Pliki konfiguracyjne pozostaną nienaruszone |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | Zaktualizuj wszystkie zainstalowane pakiety do najnowszej wersji |
| [x termux pkg update](#x-termux-pkg-update) | Zaktualizuj bazy danych apt z skonfigurowanych repozytoriów |
| [x termux pkg help](#x-termux-pkg-help) | Wyświetl informacje o pomocy dla polecenia pkg |


### x termux pkg mirror

Zarządzaj źródłami oprogramowania i przełączaj się między nimi; odpowiednik polecenia termux-change-repo


- **Użycie**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Automatycznie instaluje brakujące pakiety w Termux i wykonuje żądane polecenie. Przydatne do szybkiego używania poleceń bez ręcznej instalacji.


- **Użycie**:

```sh
x termux pkg snap <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | żądane polecenie |


### x termux pkg autoclean

Usuń wszystkie przestarzałe pakiety z pamięci podręcznej apt


- **Użycie**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

Usuń wszystkie pakiety z pamięci podręcznej apt


- **Użycie**:

```sh
x termux pkg clean
```

### x termux pkg files

Pokaż wszystkie pliki zainstalowane przez pakiety


- **Użycie**:

```sh
x termux pkg files <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | pakiety |


### x termux pkg install

Zainstaluj wskazane pakiety


- **Użycie**:

```sh
x termux pkg install|i <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | pakiety |


### x termux pkg list-all

Wypisz wszystkie pakiety dostępne w repozytoriach


- **Użycie**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

Wypisz zainstalowane pakiety


- **Użycie**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

Zainstaluj ponownie wskazane zainstalowane pakiety w najnowszej wersji


- **Użycie**:

```sh
x termux pkg reinstall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | pakiety |


### x termux pkg search

Szukaj pakietów według zapytania, na przykład według nazwy lub fragmentu opisu


- **Użycie**:

```sh
x termux pkg search <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | zapytanie |


### x termux pkg show

Pokaż podstawowe metadane, takie jak zależności


- **Użycie**:

```sh
x termux pkg show <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | pakiety |


### x termux pkg uninstall

Odinstaluj wskazane pakiety. Pliki konfiguracyjne pozostaną nienaruszone


- **Użycie**:

```sh
x termux pkg uninstall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | pakiety |


### x termux pkg upgrade

Zaktualizuj wszystkie zainstalowane pakiety do najnowszej wersji


- **Użycie**:

```sh
x termux pkg upgrade
```

### x termux pkg update

Zaktualizuj bazy danych apt z skonfigurowanych repozytoriów


- **Użycie**:

```sh
x termux pkg update
```

### x termux pkg help

Wyświetl informacje o pomocy dla polecenia pkg


- **Użycie**:

```sh
x termux pkg help
```