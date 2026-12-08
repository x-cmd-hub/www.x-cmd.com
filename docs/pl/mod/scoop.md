---
url: /pl/mod/scoop.md
---
# x scoop

Rozszerzony moduł oparty na scoop, oferujący automatyczne pobieranie, wydajne wyszukiwanie, przyspieszenie przez lustra i uzupełnianie poleceń dla bezproblemowej integracji z powłoką

## Przykłady

Wymień zainstalowane oprogramowanie

```sh
x scoop ls/list
```

Włącz aria2, aby pobierać pakiety przy użyciu wielu wątków

```sh
x scoop aria2 enable
```

Wyświetl szczegółowe informacje o Telegramie

```sh
x scoop info telegram --verbose
```

Nie używaj pamięci podręcznej i pobierz ponownie najnowszą wersję Telegrama ze źródła zdalnego

```sh
x scoop install telegram --no-cache
```

Wyświetl aktualnie dostępne buckety

```sh
x scoop bucket list
```

Dodaj znany bucket

```sh
x scoop bucket add <bucket>
```

Dodaj bucket firm trzecich

```sh
x scoop bucket add <name> <repo>
```

Pobierz z bucketa firmy trzeciej

```sh
x scoop install <bucket name>/<app_name>
```

Korzystanie z natywnych poleceń proxy

```sh
x scoop config proxy 127.0.0.0:8888
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x scoop qs](/pl/mod/scoop/qs.md) | Użyj scoop-search, aby szybko znaleźć dostępne aplikacje. |
| [x scoop aria2](/pl/mod/scoop/aria2.md) | Włącz/wyłącz aria2 |
| [x scoop config](/pl/mod/scoop/config.md) | Pobierz lub ustaw wartości konfiguracji |
| [x scoop proxy](/pl/mod/scoop/proxy.md) | Korzystanie z proxy przy użyciu modułu proxy x-cmd |
| [x scoop mirror](/pl/mod/scoop/mirror.md) | Wyświetl lub zmień bieżące lustro używane przez scoop |
| [x scoop ls](/pl/mod/scoop/ls.md) | Wymień zainstalowane aplikacje |
| [x scoop la](/pl/mod/scoop/la.md) | Wymień całe oprogramowanie, które można zainstalować |
| [x scoop ddgo](/pl/mod/scoop/ddgo.md) | Użyj DuckDuckGo, aby wyszukać istotne informacje na github.com/ScoopInstaller |
| [x scoop ddgoai](/pl/mod/scoop/ddgoai.md) | Użyj DuckDuckGo i modułu AI, aby podsumować i przefiltrować istotne informacje z github.com/ScoopInstaller |
| [x scoop --](/pl/mod/scoop/--.md) | Wykonaj natywną komendę scoop |
