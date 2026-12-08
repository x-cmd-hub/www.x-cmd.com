---
url: /pl/mod/ddgo.md
---
# x ddgo

CLI wyszukiwarki internetowej DuckDuckGo

## Przykłady

Przykład: wyszukaj informacje o bash

```sh
x ddgo bash
```

Przykład: pobierz 10 najlepszych wyników wyszukiwania bash

```sh
x ddgo --top 10 bash
```

Przykład: wyniki wyszukiwania bash podsumowane przez AI

```sh
x ddgo --ai bash
```

Przykład: wyszukaj jq na x-cmd.com i wypisz JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

Przykład: pobierz 5 wyników dla python tutorial

```sh
x ddgo dump --top 5 python tutorial
```

Przykład: wyświetl wyniki wyszukiwania w interaktywnym UI

```sh
x ddgo dump --app linux commands
```
## Wprowadzenie

Moduł ddgo to narzędzie CLI dla wyszukiwarki internetowej DuckDuckGo

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ddgo dump](/pl/mod/ddgo/dump.md) | Szukaj i wyświetlaj wyniki |
| [x ddgo --ai](/pl/mod/ddgo/--ai.md) | Użyj AI do wybrania najbardziej trafnych odpowiedzi i podsumowania odpowiedniej treści |
| [x ddgo init](/pl/mod/ddgo/init.md) | Zainicjuj konfigurację proxy w trybie interaktywnym |
| [x ddgo --cfg](/pl/mod/ddgo/--cfg.md) | Zarządzaj proxy |
