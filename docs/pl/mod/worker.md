---
url: /pl/mod/worker.md
---
# x worker

Menedżer procesów worker działający w tle, z obsługą startu, zatrzymania, zapytania, kontroli żywotności i listy.

Izoluje workery według przestrzeni nazw i nazwy, a do sprawdzenia żywotności używa odcisku procesu.


::: tip Porównanie trzech: worker = trwały proces w tle (np. demon); bgjob = jednorazowe zadanie w tle; cron = cykliczne zadanie zaplanowane.
Pełne porównanie znajdziesz w x bgjob --help.
:::


## Przykłady

Przykład: uruchom worker w tle o nazwie mytask

```sh
x worker run --name mytask -- my_command arg1
```

Przykład: zatrzymaj worker w tle o nazwie mytask

```sh
x worker stop --name mytask
```

Przykład: sprawdź, czy worker żyje

```sh
x worker isalive --name mytask
```

Przykład: pokaż informacje o workerze (PID, czas startu, stan)

```sh
x worker info --name mytask
```

Przykład: wypisz wszystkie workery

```sh
x worker ls
```

Przykład: uruchom worker we własnej przestrzeni nazw

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x worker run](/pl/mod/worker/run.md) | Uruchom proces worker w tle |
| [x worker stop](/pl/mod/worker/stop.md) | Zatrzymaj wskazany proces worker i usuń jego plik stanu |
| [x worker isalive](/pl/mod/worker/isalive.md) | Sprawdź, czy wskazany proces worker nadal działa |
| [x worker info](/pl/mod/worker/info.md) | Pokaż szczegóły workera |
| [x worker ls](/pl/mod/worker/ls.md) | Wypisz wszystkie workery |
