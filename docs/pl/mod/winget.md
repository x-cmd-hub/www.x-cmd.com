---
url: /pl/mod/winget.md
---
# x winget

W terminalach WSL2 lub Git Bash wywołuj instalator winget z wiersza poleceń, aby szybko instalować, aktualizować i zarządzać pakietami Windows

## Przykłady

Wypisz całe zainstalowane oprogramowanie

```sh
x winget ls
```

Zainstaluj 7zip za pomocą winget

```sh
x winget install 7zip
```

Ustaw źródło obrazów na chińskie mirror źródło

```sh
x winget mirror set ustc
```

Ustaw parametry serwera proxy na 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x winget mirror](/pl/mod/winget/mirror.md) | Zarządzanie źródłem lustrem winget |
| [x winget install](/pl/mod/winget/install.md) | Zainstaluj wskazaną aplikację |
| [x winget proxy](/pl/mod/winget/proxy.md) | Wyświetl lub zmień bieżący proxy używany przez winget |
| [x winget ls](/pl/mod/winget/ls.md) | Wypisz zainstalowane oprogramowanie |
| [x winget la](/pl/mod/winget/la.md) | Wypisz oprogramowanie możliwe do zainstalowania |
| [x winget ddgo](/pl/mod/winget/ddgo.md) | Użyj DuckDuckGo, aby wyszukać istotne informacje na learn.microsoft.com i github.com/microsoft/winget-pkgs |
| [x winget ddgoai](/pl/mod/winget/ddgoai.md) | Użyj DuckDuckGo i modułu AI, aby podsumować i przefiltrować istotne informacje z learn.microsoft.com i github.com/microsoft/winget-pkgs |
| [x winget --](/pl/mod/winget/--.md) | Uruchom natywną komendę winget |
