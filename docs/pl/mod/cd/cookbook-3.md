---
url: /pl/mod/cd/cookbook-3.md
---

# x cd (3) - Skrócone ścieżki i eksploracja w głąb

## Przeglądanie katalogów za pomocą skróconych ścieżek

Polecenie `c` pozwala wyszukiwać katalogi za pomocą skróconych ścieżek i przechodzić do nich.

Na przykład przy poleceniu `c /u/b`. Najpierw sprawdza, czy katalog `/u/b` istnieje. Jeśli istnieje, od razu zmienia katalog; w przeciwnym razie użytkownik może wybrać utworzenie katalogu `/u/b` albo wyszukanie podobnych katalogów (na przykład `/usr/bin`, `/Users/bun`).

```sh
c /u/b
```

Jeśli istnieje kilka podobnych katalogów, **x-cmd** udostępni interaktywną aplikację, w której użytkownik może dalej wyszukiwać i przejść do wybranego katalogu.

## Eksploracja podkatalogów w głąb

Po wykonaniu polecenia `c -f` **x-cmd** udostępnia interaktywną aplikację, która pozwala wyszukiwać wszystkie podkatalogi i przechodzić do nich.

```sh
c -f
```

Wykonanie polecenia `c -f [keyword]` sprawia, że otwarta interaktywna aplikacja wyświetla tylko podkatalogi powiązane ze słowem kluczowym.

Na przykład, aby otwarta interaktywna aplikacja wyświetlała tylko podkatalogi, których ścieżka zawiera ciąg „theme":

```sh
c -f theme
```
