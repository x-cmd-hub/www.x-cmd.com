---
url: /pl/mod/wttr/--unit.md
---
# x wttr --unit

Globalnie ustaw jednostkę temperatury i prędkości wiatru; domyślnie używany jest parametr adapt(automatyczne wykrywanie)

## Przykłady

Serwer używa odpowiedniej jednostki na podstawie adresu żądania

```sh
x wttr --unit adapt
```

Prędkość wiatru mierzona jest w kilometrach na godzinę, a temperatura w stopniach Celsjusza

```sh
x wttr --unit metric
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | Serwer używa odpowiedniej jednostki na podstawie adresu żądania |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | Prędkość wiatru mierzona jest w milach na godzinę, a temperatura w stopniach Fahrenheita |
| [x wttr --unit metric](#x-wttr-unit-metric) | Prędkość wiatru mierzona jest w kilometrach na godzinę, a temperatura w stopniach Celsjusza |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | Prędkość wiatru w metrach na sekundę, a temperatura w stopniach Celsjusza |


### x wttr --unit adapt

Serwer używa odpowiedniej jednostki na podstawie adresu żądania


- **Użycie**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

Prędkość wiatru mierzona jest w milach na godzinę, a temperatura w stopniach Fahrenheita


- **Użycie**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

Prędkość wiatru mierzona jest w kilometrach na godzinę, a temperatura w stopniach Celsjusza


- **Użycie**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

Prędkość wiatru w metrach na sekundę, a temperatura w stopniach Celsjusza


- **Użycie**:

```sh
x wttr --unit METRIC
```