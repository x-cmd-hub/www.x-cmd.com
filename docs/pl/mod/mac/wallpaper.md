---
url: /pl/mod/mac/wallpaper.md
---
# x mac wallpaper

Zarządzanie tapetą pulpitu

## Przykłady

Zobacz tapetę używaną na pulpicie 1

```sh
x mac wallpaper info 1
```

Zastąp tapetę bieżącego pulpitu obrazem znajdującym się w "$HOME/xcmd.png"

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Pobierz ścieżkę tapety wskazanego pulpitu (domyślnie 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Ustaw tapetę pulpitu na obraz ze wskazanej ścieżki pliku (należy ustawić poza trybem pełnoekranowym) |


### x mac wallpaper info

Pobierz ścieżkę tapety wskazanego pulpitu (domyślnie 1)


- **Użycie**:

```sh
x mac wallpaper info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer pulpitu |


### x mac wallpaper set

Ustaw tapetę pulpitu na obraz ze wskazanej ścieżki pliku (należy ustawić poza trybem pełnoekranowym)


- **Użycie**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka obrazu |
| `#2` | Numer pulpitu (domyślnie bieżący pulpit) |
