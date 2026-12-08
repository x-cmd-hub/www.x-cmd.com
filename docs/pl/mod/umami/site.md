---
url: /pl/mod/umami/site.md
---
# x umami site

Zarządzanie operacjami witryny i ich śledzenie

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | Wypisz wszystkie śledzone witryny |
| [x umami site create](#x-umami-site-create) | Utwórz witrynę |
| [x umami site active](#x-umami-site-active) | Pobiera liczbę aktywnych użytkowników w witrynie |
| [x umami site event](#x-umami-site-event) | Pobiera zdarzenia w podanym zakresie czasu |
| [x umami site pv](#x-umami-site-pv) | Pobiera wyświetlenia stron w podanym zakresie czasu |
| [x umami site stats](#x-umami-site-stats) | Pobiera zbiorcze statystyki witryny |
| [x umami site metric](#x-umami-site-metric) | Pobiera wskaźniki dla podanego zakresu czasu |
| [x umami site reset](#x-umami-site-reset) | Resetuje witrynę, usuwając wszystkie powiązane dane |


### x umami site ls

Wypisz wszystkie śledzone witryny


- **Przykłady**:

Wypisz witryny (domyślnie interaktywnie)

```sh
x umami site ls
```

Wypisz w formacie CSV

```sh
x umami site ls --csv
```

Wypisz w formacie TSV

```sh
x umami site ls --tsv
```

Wypisz w formacie JSON

```sh
x umami site ls --json
```

- **Użycie**:

```sh
x umami site ls
```

### x umami site create

Utwórz witrynę


- **Przykłady**:

Utwórz witrynę

```sh
x umami site create mysite example.com
```

Utwórz witrynę w zespole

```sh
x umami site create mysite example.com --teamId <team-id>
```

Utwórz witrynę z identyfikatorem udostępniania

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Użycie**:

```sh
x umami site create <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa witryny w Umami |
| `#2` | Pełna domena śledzonej witryny |


### x umami site active

Pobiera liczbę aktywnych użytkowników w witrynie


- **Przykłady**:

Pobierz aktywnych użytkowników witryny (domyślnie tabela interaktywna)

```sh
x umami site active x-cmd
```

Pobierz aktywnych użytkowników (dane surowe)

```sh
x umami site active x-cmd --raw
```

Pobierz aktywnych użytkowników w formacie JSON

```sh
x umami site active x-cmd --json
```

Pobierz aktywnych użytkowników według ID witryny

```sh
x umami site active .id=abc123
```

- **Użycie**:

```sh
x umami site active <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;websiteId&gt; |


### x umami site event

Pobiera zdarzenia w podanym zakresie czasu


- **Przykłady**:

Pobierz zdarzenia witryny (domyślnie tabela interaktywna)

```sh
x umami site event x-cmd
```

Pobierz zdarzenia witryny (dane surowe)

```sh
x umami site event x-cmd --raw
```

Pobierz zdarzenia witryny w formacie JSON

```sh
x umami site event x-cmd --json
```

Pobierz zdarzenia według dnia

```sh
x umami site event x-cmd --unit day
```

Pobierz zdarzenia w zakresie czasu

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

Pobierz zdarzenia ze strefą czasową

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Użycie**:

```sh
x umami site event <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;websiteId&gt; |


### x umami site pv

Pobiera wyświetlenia stron w podanym zakresie czasu


- **Przykłady**:

Pobierz wyświetlenia stron (domyślnie tabela interaktywna)

```sh
x umami site pv x-cmd
```

Pobierz wyświetlenia stron (dane surowe)

```sh
x umami site pv x-cmd --raw
```

Pobierz wyświetlenia stron w formacie JSON

```sh
x umami site pv x-cmd --json
```

Pobierz wyświetlenia stron według dnia

```sh
x umami site pv x-cmd --unit day
```

Pobierz wyświetlenia stron według miesiąca

```sh
x umami site pv x-cmd --unit month
```

Pobierz wyświetlenia stron w zakresie czasu

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

Pobierz wyświetlenia stron ze strefą czasową

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Użycie**:

```sh
x umami site pv <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |


### x umami site stats

Pobiera zbiorcze statystyki witryny


- **Przykłady**:

Pobierz statystyki witryny (domyślnie tabela interaktywna)

```sh
x umami site stat x-cmd
```

Pobierz wyjście w formacie surowym

```sh
x umami site stat x-cmd --raw
```

Pobierz statystyki w formacie JSON

```sh
x umami site stat x-cmd --json
```

Filtruj statystyki według kraju

```sh
x umami site stat x-cmd --country CN
```

Filtruj statystyki według systemu operacyjnego

```sh
x umami site stat x-cmd --os linux
```

- **Użycie**:

```sh
x umami site stats <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;websiteId&gt; |


### x umami site metric

Pobiera wskaźniki dla podanego zakresu czasu


- **Przykłady**:

Pobierz statystyki adresów URL (domyślnie tabela interaktywna)

```sh
x umami site metric x-cmd --type url
```

Pobierz statystyki adresów URL (dane surowe)

```sh
x umami site metric x-cmd --type url --raw
```

Pobierz rozkład według krajów

```sh
x umami site metric x-cmd --type country
```

Pobierz statystyki przeglądarek

```sh
x umami site metric x-cmd --type browser
```

Pobierz statystyki systemów operacyjnych

```sh
x umami site metric x-cmd --type os
```

Pobierz statystyki urządzeń

```sh
x umami site metric x-cmd --type device
```

Pobierz statystyki źródeł odesłań

```sh
x umami site metric x-cmd --type referrer
```

Pobierz statystyki zdarzeń

```sh
x umami site metric x-cmd --type event
```

Pobierz 10 najpopularniejszych adresów URL

```sh
x umami site metric x-cmd --type url --limit 10
```

Pobierz rozkład według krajów w zakresie czasu

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Użycie**:

```sh
x umami site metric <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |


### x umami site reset

Resetuje witrynę, usuwając wszystkie powiązane dane


- **Przykłady**:

Resetuj witrynę (usuń wszystkie dane)

```sh
x umami site reset x-cmd
```

Resetuj witrynę według ID

```sh
x umami site reset .id=abc123
```

- **Użycie**:

```sh
x umami site reset <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |
