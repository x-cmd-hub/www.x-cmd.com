---
url: /pl/mod/cron.md
---
# x cron

Lekki harmonogram zadań cron z dodawaniem, usuwaniem, listowaniem i testowaniem dopasowania.

Zadania są izolowane w przestrzeniach nazw z obsługą strefy czasowej dla każdej przestrzeni nazw.

Obsługuje standardowy format czasu cron (min godzina dzień miesiąc dzień tygodnia).

Każde zadanie jest przechowywane jako katalog zawierający wzorzec cron, skrypt cmd

i opcjonalny opis.


::: tip Porównanie trzech: cron = cykliczne zadanie harmonogramowane (misja cron z wieloma zadaniami); bgjob = jednorazowe zadanie w tle; worker = trwały proces w tle (np. demon).
Pełne porównanie: x bgjob --help.
:::


## Przykłady

Przykład: Dodaj zadanie z opisem uruchamiane co 5 minut

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

Przykład: Dodaj zadanie jednorazowe

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

Przykład: Wyświetl wszystkie zadania

```sh
x cron ls
```

Przykład: Usuń zadanie

```sh
x cron rm myjob
```

Przykład: Sprawdź, czy bieżący czas pasuje do wzorca cron

```sh
x cron match "*/5 * * * *"
```

Przykład: Sprawdź, czy określony czas pasuje do wzorca cron

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

Przykład: Ustaw strefę czasową harmonogramu dla bieżącej przestrzeni nazw

```sh
x cron tz Asia/Shanghai
```

Przykład: Uruchom demona cron

```sh
x cron service start
```

Przykład: Debuguj demona przestrzeni nazw na pierwszym planie

```sh
x cron run --ns mynamespace
```

Przykład: Ręcznie uruchom zadanie jednorazowe

```sh
x cron runonce
```

Przykład: Bezpośrednio wykonaj określone zadanie w celu przetestowania

```sh
x cron exec myjob
```

Przykład: Wyświetl szczegóły ostatniego wykonania zadania

```sh
x cron history myjob
```

Przykład: Wyświetl szczegóły wykonania dla konkretnego znacznika czasu

```sh
x cron history myjob 1715673705
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cron add](/pl/mod/cron/add.md) | Dodaj zadanie cron |
| [x cron rm](/pl/mod/cron/rm.md) | Usuń zadanie po nazwie |
| [x cron ls](/pl/mod/cron/ls.md) | Wyświetl wszystkie zadania w bieżącej przestrzeni nazw (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd) |
| [x cron match](/pl/mod/cron/match.md) | Sprawdź, czy czas pasuje do wzorca cron (domyślnie używa bieżącego czasu) |
| [x cron tz](/pl/mod/cron/tz.md) | Skonfiguruj strefę czasową harmonogramowania zadań |
| [x cron run](/pl/mod/cron/run.md) | Uruchom demona cron na pierwszym planie (pętla, co minutę sprawdza i uruchamia pasujące zadania) |
| [x cron runonce](/pl/mod/cron/runonce.md) | Uruchom raz wszystkie zadania pasujące do bieżącego czasu (bez pętli) |
| [x cron history](/pl/mod/cron/history.md) | Wyświetl szczegóły wykonania zadania cron (pokazuje ostatnie, jeśli znacznik czasu jest pominięty) |
| [x cron exec](/pl/mod/cron/exec.md) | Bezpośrednio wykonaj polecenie określonego zadania (pomija dopasowanie czasu cron, do testowania) |
| [x cron service](/pl/mod/cron/service.md) | Zarządzaj demonem cron |
