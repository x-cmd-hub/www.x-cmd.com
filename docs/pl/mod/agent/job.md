---
url: /pl/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Zarządzaj długoterminowymi zadaniami iteracyjnymi (tworzenie, wykonywanie, monitorowanie, zatrzymywanie)


::: tip Wyjaśnienie przepływu pracy job:
1. run tworzy zadanie, AI automatycznie generuje plan wykonania i wykonuje iteracje
2. W każdej iteracji AI wykonuje jedno podzadanie i aktualizuje postęp
3. Zatrzymuje się, gdy wszystkie podzadania są ukończone lub osiągnięto max-iterations, i generuje DONE.md
4. Użyj status, aby w dowolnym momencie sprawdzić postęp, stop, aby wymusić zakończenie



init, iter i exec to implementacje wewnętrzne. Użytkownicy tworzą zadania przez run.
:::

::: tip Wskazówki dotyczące job-id:
- Niestandardowy ID: `x agent run --job-id fix-bug-123 "Fix login"`
- Śledzenie między poleceniami: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- Domyślny ID: format znacznika czasu, np. 260527_193035
:::

::: tip Opcje formatu wyjścia:
- Domyślny (tty): interaktywna tabela z wybieranymi akcjami
- --tsv: rozdzielany tabulatorami, dobrze nadaje się do filtrowania w CLI `x agent job ls --active | grep error`
- --yml: ustrukturyzowany YAML, dobry do analizy przez AI i skryptów
- --csv: rozdzielany przecinkami, zgodny z Excelem
:::


## Przykłady

Przykład: utwórz i uruchom zadanie, iteruj automatycznie do ukończenia

```sh
x agent run "Refactor authentication module"
```

Przykład: podany job-id + limit iteracji, łatwe śledzenie

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

Przykład: lista aktywnych zadań w YAML (analizowalna przez AI)

```sh
x agent job ls --yml --active
```

Przykład: wyświetl pełny stan zadania (YAML z listą plików i stanem wykonania)

```sh
x agent job status --job-id auth-fix --yml
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | Wyświetl wszystkie zadania z wieloma formatami i filtrami |
| [x agent job status](#x-agent-job-status) | Wyświetl szczegółowy stan pojedynczego zadania (postęp, iteracje, pliki, stan wykonania).

Kolorowe wyróżnienie w tty, czyste ustrukturyzowane dane z --yml. |
| [x agent job run](#x-agent-job-run) | Uruchom zadanie z predefiniowaną konfiguracją agenta, automatycznie zbuduj prompt i wykonaj. |
| [x agent job stop](#x-agent-job-stop) | Zatrzymaj proces w tle wskazanego zadania (stan zadania zostanie zachowany) |
| [x agent job retry](#x-agent-job-retry) | Uruchom ponownie istniejące zadanie, zachowaj opis i konfigurację, wyczyść stary stan wykonania |
| [x agent job rm](#x-agent-job-rm) | Usuń katalog wskazanego zadania (uruchomione zadania trzeba najpierw zatrzymać) |


### x agent job ls

Wyświetl wszystkie zadania z wieloma formatami i filtrami


- **Przykłady**:

Przykład: wybór interaktywny w terminalu, poza tym TSV

```sh
x agent job ls
```

Przykład: lista aktywnych zadań w YAML (czytelna dla AI)

```sh
x agent job ls --active --yml
```

Przykład: eksport ukończonych zadań do CSV

```sh
x agent job ls --completed --csv > done.csv
```

Przykład: lista nieudanych zadań w YAML

```sh
x agent job ls --failed --yml
```

Przykład: wyświetl zadania we własnym katalogu

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Użycie**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--job-dir` |  | Podaj katalog nadrzędny zadań (domyślnie ~/.x-cmd/data/agent/job/) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--active` | Pokaż tylko aktywne zadania (z PLAN.md, ale bez DONE.md) |
| `--completed` | Pokaż tylko ukończone zadania (z DONE.md) |
| `--failed` | Pokaż tylko nieudane zadania (istnieje ERROR.md lub kod wyjścia różny od 0) |
| `--csv` | Format CSV (nadaje się do importu do Excela) |
| `--tsv` | Format TSV (domyślny poza tty, dobry do potoków) |
| `--yml` | Format YAML (ustrukturyzowany, dobry do analizy przez AI i skryptów) |
| `--app` | Tryb interaktywnej aplikacji (domyślny w tty, klikalne przeglądanie/usuwanie) |


### x agent job status

Wyświetl szczegółowy stan pojedynczego zadania (postęp, iteracje, pliki, stan wykonania).

Kolorowe wyróżnienie w tty, czyste ustrukturyzowane dane z --yml.



::: tip Opis pól wyjściowych status:
- job/jobdir: ID zadania i pełna ścieżka katalogu
- status: stan zadania (active/completed/failed/interrupted/unknown)
- running: czy proces w tle jest aktywny (przez worker isalive)
- progress: procent ukończenia i postęp TODO
- iteration: bieżąca / maksymalna liczba iteracji
- ai: stan AI, typ pracy, sygnał zakończenia, rekomendacja
- stats: zmienione pliki, stan testów, liczba odpowiedzi
- time: znaczniki czasu utworzenia i aktualizacji
- core_files: lista plików kluczowych (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md itd.)
- response_files: lista plików odpowiedzi z poprzednich iteracji

--yml stabilne pola: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description wartości status: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Przykłady**:

Przykład: wyświetl stan najnowszego zadania (kolorowo)

```sh
x agent job status
```

Przykład: podany job-id, wyjście YAML (analizowalne przez AI)

```sh
x agent job status --job-id mytask --yml
```

Przykład: wyświetl według ścieżki katalogu

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

Przykład: pobierz status i podsumuj za pomocą AI

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Przykład: format zoptymalizowany pod LLM z przewodnikiem czytania i zawartością DONE.md

```sh
x agent job status --llms
```

- **Użycie**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka katalogu zadania (argument pozycyjny, alternatywa dla --job-dir) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--job-dir` |  | Podaj ścieżkę katalogu zadania |
| `--job-id` |  | Podaj ID zadania (najwygodniejsze, bez pełnej ścieżki) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wymuś czyste wyjście YAML (bez kolorów, ustrukturyzowane, przyjazne AI) |
| `--llms` | Wyjście zoptymalizowane pod LLM (przewodnik czytania + dane YAML + automatycznie osadzona zawartość DONE.md) |


### x agent job run

Uruchom zadanie z predefiniowaną konfiguracją agenta, automatycznie zbuduj prompt i wykonaj.



::: tip Skrót: `x agent run` jest równoważny `x agent job run`
Pełne parametry i przykłady zobacz w `x agent run --help`
:::


- **Użycie**:

```sh
x agent job run
```

### x agent job stop

Zatrzymaj proces w tle wskazanego zadania (stan zadania zostanie zachowany)


- **Przykłady**:

Przykład: zatrzymaj wskazane zadanie

```sh
x agent job stop --job-id job-260527_193035
```

Przykład: zatrzymaj pierwsze uruchomione zadanie

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Użycie**:

```sh
x agent job stop [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--job-id` |  | ID zadania do zatrzymania |


### x agent job retry

Uruchom ponownie istniejące zadanie, zachowaj opis i konfigurację, wyczyść stary stan wykonania


- **Przykłady**:

Przykład: uruchom ponownie istniejące zadanie my-task

```sh
x agent job retry --job-id my-task
```

Przykład: uruchom ponownie zachowując istniejący plan

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Użycie**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--job-id` |  | ID zadania do ponownego uruchomienia (musi już istnieć) |
| `--job-dir` |  | Podaj katalog nadrzędny zadań |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--keep-plan` | Zachowaj istniejący PLAN.md, nie generuj ponownie |
| `--max-iterations` | Maksymalna liczba iteracji ponownego uruchomienia |
| `--harness` | Podaj harness AI |


### x agent job rm

Usuń katalog wskazanego zadania (uruchomione zadania trzeba najpierw zatrzymać)


- **Przykłady**:

Przykład: usuń zadanie my-task

```sh
x agent job rm --job-id my-task
```

- **Użycie**:

```sh
x agent job rm [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--job-id` |  | ID zadania do usunięcia |
| `--job-dir` |  | Podaj katalog nadrzędny zadań |
