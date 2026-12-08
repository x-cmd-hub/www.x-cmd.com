---
url: /pl/mod/smart.md
---
# x smart

smartctl to narzędzie do sterowania i monitorowania dysków, służące do sprawdzania stanu zdrowia dysków, w tym danych SMART (Self-Monitoring, Analysis, and Reporting Technology).

Ten moduł ma pomóc użytkownikom szybko korzystać z narzędzia smartctl bez instalowania, a także zapewnia interaktywny sposób wyświetlania lokalnych urządzeń dyskowych, dzięki czemu łatwo wybrać dysk do sprawdzenia.


::: tip Polecenie smartctl musi być uruchamiane z uprawnieniami root, aby można było uzyskać dostęp do danych SMART dysku.
Jeśli jesteś użytkownikiem Linuxa, moduł sudo zostanie automatycznie wywołany w celu uruchomienia polecenia, bez konieczności dodawania przedrostka sudo
:::


## Przykłady

Wypisz wszystkie dostępne ścieżki dysków

```sh
x smart --ls
```

Otworzyć interaktywny interfejs użytkownika, aby wybrać dysk i wyświetlić wszystkie informacje SMART

```sh
x smart
```

wyświetla w systemie macOS wszystkie informacje SMART dysku /dev/disk0

```sh
x smart -a /dev/disk0
```

Wygeneruj raport za pomocą Gemini na podstawie informacji SMART dysku

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

Otwórz interaktywną sesję Gemini, aby omówić informacje SMART dysku

```sh
x smart -a /dev/disk0 | @gemini
```

Wyszukaj w witrynie smartmontools.com treści związane z "disk health" i wyświetl wyniki wyszukiwania w interaktywnym formacie tabeli.

```sh
x smart : disk health
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x smart --app](/pl/mod/smart/--app.md) | Interaktywnie wyświetl wszystkie informacje SMART dysku |
| [x smart --ls](/pl/mod/smart/--ls.md) | Wypisz dostępne ścieżki dysków |
| [x smart ddgo](/pl/mod/smart/ddgo.md) | Wyszukiwać istotne informacje w witrynie smartmontools.com za pomocą DuckDuckGo |
