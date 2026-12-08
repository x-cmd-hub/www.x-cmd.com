---
url: /pl/mod/umami/event.md
---
# x umami event

Pobierz dane zdarzeń

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Pobiera liczbę zdarzeń i kluczy pól witryny w podanym zakresie czasu |
| [x umami event field](#x-umami-event-field) | Pobiera liczbę kluczy i wartości pól witryny w podanym zakresie czasu |
| [x umami event stat](#x-umami-event-stat) | Pobiera zbiorcze zestawienie zdarzeń, pól i rekordów witryny w podanym zakresie czasu |


### x umami event ls

Pobiera liczbę zdarzeń i kluczy pól witryny w podanym zakresie czasu


- **Przykłady**:

Pobierz listę zdarzeń (domyślnie tabela interaktywna)

```sh
x umami event ls x-cmd
```

Pobierz zdarzenia w formacie CSV

```sh
x umami event ls x-cmd --csv
```

Pobierz zdarzenia w formacie JSON

```sh
x umami event ls x-cmd --raw
```

Pobierz zdarzenia w zakresie czasu

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Filtruj według nazwy zdarzenia

```sh
x umami event ls x-cmd --event pageview
```

- **Użycie**:

```sh
x umami event ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |


### x umami event field

Pobiera liczbę kluczy i wartości pól witryny w podanym zakresie czasu


- **Przykłady**:

Pobierz statystyki pól zdarzeń (domyślnie tabela interaktywna)

```sh
x umami event field x-cmd
```

Pobierz statystyki pól w formacie CSV

```sh
x umami event field x-cmd --csv
```

Pobierz statystyki pól w formacie JSON

```sh
x umami event field x-cmd --raw
```

Pobierz statystyki pól w zakresie czasu

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Użycie**:

```sh
x umami event field <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |


### x umami event stat

Pobiera zbiorcze zestawienie zdarzeń, pól i rekordów witryny w podanym zakresie czasu


- **Przykłady**:

Pobierz podsumowanie statystyk zdarzeń

```sh
x umami event stat x-cmd
```

Pobierz statystyki w formacie JSON

```sh
x umami event stat x-cmd --json
```

Pobierz statystyki w zakresie czasu

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Użycie**:

```sh
x umami event stat <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;workflow_id&gt; |
