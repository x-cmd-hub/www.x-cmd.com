---
url: /pl/mod/worker/stop.md
---
# x worker stop

Zatrzymaj wskazany proces worker i usuń jego plik stanu


::: tip
Proces się zawiesił? Zwiększ --timeout (domyślnie 3 s); po przekroczeniu limitu czasu wysyłany jest SIGKILL. Logi i pliki cmd są zachowywane
:::


## Użycie

```sh
x worker stop [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw |
| `--name` |  | Określ nazwę workera |
| `--timeout` |  | Liczba sekund oczekiwania na SIGTERM przed wymuszonym SIGKILL |
