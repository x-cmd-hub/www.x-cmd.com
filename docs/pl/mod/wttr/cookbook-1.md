---
url: /pl/mod/wttr/cookbook-1.md
---

# x wttr - Przeglądarka prognozy pogody

## Szybki start

Moduł `x wttr` pobiera informacje o prognozie pogody przez `wttr.in`. Domyślnie automatycznie wykrywa Twój adres IP i pokazuje pogodę dla Twojej lokalizacji. Możesz też wskazać miasto lub inną lokalizację za pomocą kodów lotnisk (IATA), współrzędnych GPS lub kodów regionów.

### Pogoda dla bieżącej lokalizacji

Wystarczy uruchomić `x wttr`, aby zobaczyć prognozę pogody dla bieżącej lokalizacji:

```bash
x wttr
```

### Pogoda dla wybranego miejsca

Aby sprawdzić pogodę w innym miejscu, dodaj nazwę lokalizacji po poleceniu. Na przykład, aby sprawdzić pogodę w Zhongshan:

```bash
x wttr zhongshan
```

### Faza księżyca

`x wttr` potrafi także pokazywać informacje o fazie księżyca. Domyślnie wyświetla bieżącą fazę, a po podaniu daty pokaże fazę księżyca dla tej daty:

```bash
x wttr moon  # Pokaż bieżącą fazę księżyca
x wttr moon@2024-03-08 # Pokaż fazę księżyca na 8 marca 2024
```

## Zaawansowane użycie

### Użycie parametru `--api` do własnych zapytań

`wttr.in` udostępnia bogaty zestaw parametrów API. Możesz użyć parametru `--api`, aby dostosować zapytanie. Na przykład, aby zobaczyć pogodę na dziś:

```bash
x wttr --api ?1
```

### Użycie parametru `--unit` do ustawienia jednostek

Możesz użyć parametru `--unit`, aby globalnie ustawić jednostki temperatury i prędkości wiatru. Domyślnie `x wttr` automatycznie dobiera odpowiednie jednostki na podstawie lokalizacji zapytania. Na przykład, aby używać Celsjusza i km/h:

```bash
x wttr --unit c,kmh
```

## Więcej informacji

`wttr.in` udostępnia bardzo szczegółowe informacje o pogodzie, w tym:

* Bieżące warunki pogodowe
* Temperatura
* Wilgotność
* Prędkość i kierunek wiatru
* Prognoza pogody na najbliższe kilka dni (domyślnie 3 dni)
* Pogoda rano, w południe, wieczorem i w nocy

Więcej informacji znajdziesz na [oficjalnej stronie wttr.in](https://wttr.in) lub na naszej stronie głównej: [https://x-cmd.com](https://x-cmd.com)
