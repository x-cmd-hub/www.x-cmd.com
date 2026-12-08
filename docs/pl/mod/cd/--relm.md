---
url: /pl/mod/cd/--relm.md
---
# x cd --relm

Zarządzanie relm


::: tip Nazwa relm [ws&#124;git&#124;nm&#124;lm] jest już zajęta.
:ws   wskazuje na bieżący katalog główny przestrzeni roboczej .x-cmd

  :git  wskazuje na bieżący katalog .git

  :nm   wskazuje na bieżący katalog .node_modules

  :lm   wskazuje na bieżący katalog .lua_modules
:::


## Przykłady

Wypisz wszystkie wartości relm zdefiniowane w środowisku

```sh
c -r ls
```

Pobierz katalog relm o nazwie git

```sh
c -r get git
```

Zdefiniuj alias własnych ścieżek i przejdź do odpowiadającego katalogu

```sh
c -r set t /path/to/directory
c :t

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | Wypisz predefiniowane i własne relm |
| [x cd --relm set](#x-cd-relm-set) | Ustaw niestandardowy katalog relm |
| [x cd --relm get](#x-cd-relm-get) | Pobierz wskazany katalog relm |
| [x cd --relm rm](#x-cd-relm-rm) | Usuń wskazany katalog relm |
| [x cd --relm cd](#x-cd-relm-cd) | Przejdź do wskazanego katalogu relm |


### x cd --relm ls

Wypisz predefiniowane i własne relm


- **Użycie**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

Ustaw niestandardowy katalog relm


- **Użycie**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa relm |
| `#2` | Ścieżka katalogu |


### x cd --relm get

Pobierz wskazany katalog relm


- **Użycie**:

```sh
x cd --relm|-r get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa relm |


### x cd --relm rm

Usuń wskazany katalog relm


- **Użycie**:

```sh
x cd --relm|-r rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa relm |


### x cd --relm cd

Przejdź do wskazanego katalogu relm


- **Użycie**:

```sh
x cd --relm|-r cd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa relm |
