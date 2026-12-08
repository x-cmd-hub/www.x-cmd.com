---
url: /pl/mod/hn.md
---
# x hn

Przeglądanie Hacker News w wierszu poleceń, domyślnie wyświetlane są najlepsze wpisy. Linki do HN i artykułów można otworzyć klawiszami o i u

## Przykłady

Przykład: Wyświetl najlepsze wpisy HN

```sh
x hn
```

Przykład: Wyświetl najnowsze wpisy HN

```sh
x hn new
```

Przykład: Wyświetl najlepsze wpisy HN

```sh
x hn best
```

Przykład: Wyświetl wpisy z pytaniami na HN

```sh
x hn ask
```

Przykład: Wyświetl wpisy show na HN

```sh
x hn show
```

Przykład: Wyświetl ogłoszenia o pracę na HN

```sh
x hn job
```

Przykład: Wyszukaj nodejs w Hacker News

```sh
x hn : nodejs
```

Przykład: Wyszukiwanie wspierane przez AI dla llama3

```sh
x hn :: llama3
```

Przykład: Wyświetl wpis o ID 12345

```sh
x hn item 12345
```

Przykład: Wyświetl profil użytkownika dang

```sh
x hn user dang
```

Przykład: Oblicz indeks h użytkownika dang

```sh
x hn hi dang
```

Przykład: Wyświetl najlepsze wpisy 11-20 w formacie JSON

```sh
x hn top --json 11,20
```

Przykład: Wyświetl najlepsze wpisy w trybie podglądu

```sh
x hn best --preview
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hn new](/pl/mod/hn/new.md) | Wyświetl najnowsze wpisy HN |
| [x hn top](/pl/mod/hn/top.md) | Wyświetl najlepsze wpisy HN |
| [x hn best](/pl/mod/hn/best.md) | Wyświetl najlepsze wpisy HN |
| [x hn ask](/pl/mod/hn/ask.md) | Wyświetl wpisy z pytaniami na HN |
| [x hn show](/pl/mod/hn/show.md) | Wyświetl wpisy show na HN |
| [x hn job](/pl/mod/hn/job.md) | Wyświetl ogłoszenia o pracę na HN |
| [x hn item](/pl/mod/hn/item.md) | Wyświetl zawartość wskazanego wpisu |
| [x hn user](/pl/mod/hn/user.md) | Wyświetl informacje o danych użytkownika |
| [x hn hi](/pl/mod/hn/hi.md) | Obliczanie indeksu h użytkownika |
| [x hn init](/pl/mod/hn/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x hn cfg](/pl/mod/hn/cfg.md) | Zarządzaj elementami konfiguracji, takimi jak czas przechowywania danych, lokalizacja danych i proxy itp. |
| [x hn cur](/pl/mod/hn/cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x hn ddgo](/pl/mod/hn/ddgo.md) | Wyszukiwanie informacji w witrynie Hacker News za pomocą DuckDuckGo |
| [x hn ddgoai](/pl/mod/hn/ddgoai.md) | Wyszukiwanie informacji w witrynie Hacker News za pomocą DuckDuckGo i AI |
