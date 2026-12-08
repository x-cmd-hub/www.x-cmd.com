---
url: /pl/mod/bwh/info.md
---
# x bwh info

Wyświetl szczegółowe informacje o swojej VPS.

## Przykłady

Pobierz informacje o VPS i wypisz je w terminalu

```sh
x bwh info get
```

Wyświetl informacje o działającym VPS

```sh
x bwh info live
```

Pobierz informacje o aktualnie używanym systemie VPS oraz opcjonalnie o zainstalowanych

```sh
x bwh info availableos
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | Pobierz informacje o VPS |
| [x bwh info live](#x-bwh-info-live) | Wyświetl informacje o działającym VPS |
| [x bwh info availableos](#x-bwh-info-availableos) | Pobierz informacje o zainstalowanych i dostępnych systemach VPS |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Zwraca tablicę z szczegółowym dziennikiem audytu wyświetlanym w sekcji Audit Log w KiwiVM. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | Gdy w krótkim czasie wykonujesz zbyt wiele wywołań API, KiwiVM API może zacząć odrzucać Twoje żądania na kilka minut. To wywołanie pozwala monitorować tę kwestię. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Zwraca tablicę dwuwymiarową ze szczegółowymi statystykami użycia wyświetlanymi w sekcji Detailed Statistics w KiwiVM. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Pobierz informacje dotyczące zawieszenia usługi. |
| [x bwh info brief](#x-bwh-info-brief) | krótki raport o wykorzystaniu danych i czasie następnego resetu |


### x bwh info get

Pobierz informacje o VPS


- **Użycie**:

```sh
x bwh info get
```

### x bwh info live

Wyświetl informacje o działającym VPS


- **Użycie**:

```sh
x bwh info live
```

### x bwh info availableos

Pobierz informacje o zainstalowanych i dostępnych systemach VPS


- **Użycie**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Zwraca tablicę z szczegółowym dziennikiem audytu wyświetlanym w sekcji Audit Log w KiwiVM.


- **Użycie**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

Gdy w krótkim czasie wykonujesz zbyt wiele wywołań API, KiwiVM API może zacząć odrzucać Twoje żądania na kilka minut. To wywołanie pozwala monitorować tę kwestię.


- **Użycie**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Zwraca tablicę dwuwymiarową ze szczegółowymi statystykami użycia wyświetlanymi w sekcji Detailed Statistics w KiwiVM.


- **Użycie**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Pobierz informacje dotyczące zawieszenia usługi.


- **Użycie**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

krótki raport o wykorzystaniu danych i czasie następnego resetu


- **Użycie**:

```sh
x bwh info brief
```