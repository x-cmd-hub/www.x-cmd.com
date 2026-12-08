---
url: /pl/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[Eksperymentalne] Wyodrębnia statystyki kosztów i efektywności na turę z dzienników sesji agentów AI


::: tip ⚠️ Funkcja eksperymentalna
Nazwa polecenia, struktura podpoleceń i format pól wyjściowych mogą zmienić się w przyszłych wersjach — nie używaj w skryptach produkcyjnych.

Opinie mile widziane: https://github.com/x-cmd/x-cmd
:::

::: tip stat wyodrębnia z logów sesji agentów AI ustrukturyzowane statystyki dla każdego turna w celu rozliczania kosztów i oceny efektywności.
Turn = od wysłania wiadomości przez użytkownika do ukończenia pełnej odpowiedzi AI (w tym pętli wywołań narzędzi).

Każdy turn zawiera 12 pól: liczbę tokenów wejściowych/wyjściowych/rozumowania/cache, liczbę wywołań API, czas oczekiwania użytkownika, human_ratio, human_message (tekst wprowadzony przez człowieka, semantyczna kotwica do grupowania według typu zadania) itd.
:::

::: tip Format wyjścia zależnie od odbiorcy:
text   czytelny dla człowieka: podsumowanie + użycie modeli + wskazane turny + anomalie + wyróżnienia (domyślnie)

  brief  zwięźle dla człowieka: podsumowanie na jednym ekranie + opisane anomalie + trendy, do okna terminalu/czatu

  tsv    dla agentów AI: nagłówek + rozdzielane tabulatorami, wszystkie pola na turn, dla awk/Excel

  json   dla agentów AI: tablica JSON, wszystkie pola na turn, dla jq/skryptów
:::

::: tip Dwa sposoby znalezienia sesji (wzajemnie się wykluczają):
&lt;file&gt;          podaj bezpośrednio ścieżkę pliku JSONL

  --session-id    podaj UUID sesji, wyszukiwane automatycznie w ~/.claude/projects/

                  najpierw szuka projektu wyznaczonego przez cwd, potem wszystkich projektów
:::

::: tip
Szacunki kosztów są w CNY. Wbudowane ceny obejmują główne modele Claude / DeepSeek / GLM / MiniMax.
:::

::: tip Podpolecenie cross zapewnia statystyki między sesjami — analizuje kilka JSONL sesji naraz i emituje dane per turn.
Dodaje kolumnę session_id (do identyfikowalności) względem parse; obsługuje tylko tsv / json (bez text / brief).

Agenci AI konsumują wyjście tsv, klasyfikują zadania przez human_message, a następnie agregują za pomocą awk.

Wybór sesji: --session-id id1,id2,... (konkretne sesje) lub --all (wszystkie sesje, z opcjonalnymi filtrami --since / --until / --project).
:::

::: tip
Polecenie pricing wyświetla wbudowaną tabelę cen modeli (CNY/milion tokenów). Agenci AI wywołują pricing, aby uzyskać ceny jednostkowe, a następnie mnożą je przez dane tokenów z cross, aby oszacować koszty.
:::


## Przykłady

Przykład: analiza sesji Claude Code po UUID (raport czytelny dla człowieka)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Przykład: analiza pliku JSONL po ścieżce

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

Przykład: zwięzłe podsumowanie jako kontekst dla agenta AI

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Przykład: eksport TSV do obróbki w Excel/awk

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

Przykład: pokaż wszystkie turny (domyślnie tylko wskazane)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Przykład: statystyki między sesjami — wszystkie turny z ostatnich 30 dni jako TSV; agent AI grupuje po human_message do agregacji na poziomie zadań

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Przykład: statystyki między sesjami — podaj wiele UUID sesji, wyjście JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Przykład: statystyki między sesjami — filtruj po projekcie, agreguj po modelu z awk

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

Przykład: wyświetl wbudowaną tabelę cen modeli (CNY/milion tokenów) do obliczania kosztów przez agenta AI

```sh
x agent stat pricing --format tsv
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | Analizuj dziennik sesji agenta AI, wyodrębniaj statystyki per turn |
| [x agent stat cross](#x-agent-stat-cross) | Statystyki między sesjami — analizuje wiele sesji Claude Code do pojedynczego strumienia danych per turn z kolumną session_id, do agregacji zadań przez agenta AI po human_message |
| [x agent stat pricing](#x-agent-stat-pricing) | Wyświetl wbudowaną tabelę cen modeli (CNY/milion tokenów) do obliczania kosztów między sesjami przez agenta AI |


### x agent stat parse

Analizuj dziennik sesji agenta AI, wyodrębniaj statystyki per turn


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Analizuj plik JSONL sesji Claude Code |


### x agent stat parse claude

Analizuj plik JSONL sesji Claude Code


- **Przykłady**:

Przykład: analiza po UUID (najczęstsze, plik lokalizowany automatycznie)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Przykład: analiza po ścieżce pliku

```sh
x agent stat parse claude ./session.jsonl
```

Przykład: zwięzłe podsumowanie do wykorzystania przez AI

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Przykład: wyjście JSON + jq do wydobycia modeli per turn

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

Przykład: analiza przyrostowa (pomiń pierwszy 1 MB)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

Przykład: pokaż wszystkie turny (w tym housekeeping)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Przykład: ukryj treści wprowadzone przez ludzi (kod, sekrety itp.) przy udostępnianiu/eksporcie

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Użycie**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku JSONL sesji Claude Code (alternatywa dla --session-id) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--session-id` |  | UUID sesji Claude Code, automatycznie wyszukiwane w ~/.claude/projects/ (alternatywa dla &lt;file&gt;) |
| `--offset` |  | Przesunięcie bajtowe dla analizy przyrostowej (pomija już przetworzone bajty) |
| `--format` |  | Format wyjściowy |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Pokaż wszystkie turny w tabeli szczegółów (domyślnie tylko wskazane przez anomalie/wyróżnienia) |
| `--no-human-message` | Pomijaj pole human_message (pusta komórka tsv, json null; struktura kolumn/pól bez zmian). Stosuj przy udostępnianiu/eksporcie wyników — wprowadzane przez ludzi treści mogą zawierać kod, sekrety lub tekst biznesowy. |


### x agent stat cross

Statystyki między sesjami — analizuje wiele sesji Claude Code do pojedynczego strumienia danych per turn z kolumną session_id, do agregacji zadań przez agenta AI po human_message


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | Analizuj wiele plików JSONL sesji Claude Code, wypisuj statystyki per turn z session_id. Tylko formaty tsv / json (bez raportu czytelnego dla człowieka); zaprojektowane do wykorzystania przez agentów AI. |


### x agent stat cross claude

Analizuj wiele plików JSONL sesji Claude Code, wypisuj statystyki per turn z session_id. Tylko formaty tsv / json (bez raportu czytelnego dla człowieka); zaprojektowane do wykorzystania przez agentów AI.


- **Przykłady**:

Przykład: wszystkie turny z ostatnich 30 dni jako TSV; agent AI grupuje po human_message do agregacji na poziomie zadań

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Przykład: wiele sesji jako JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Przykład: filtruj po projekcie + czasie

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

Przykład: ukryj treści wprowadzone przez ludzi przy udostępnianiu wyników

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Użycie**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--session-id` |  | UUID sesji oddzielone przecinkami (alternatywa dla --all) |
| `--since` |  | Sekundy epoki Unix; tylko sesje z pierwszym znacznikiem czasu &gt;= tej wartości (wymaga --all) |
| `--until` |  | Sekundy epoki Unix; tylko sesje z pierwszym znacznikiem czasu &lt; tej wartości (wymaga --all) |
| `--project` |  | Filtruj po dokładnej nazwie katalogu projektu (wymaga --all). Nazwa katalogu = podkatalog w ~/.claude/projects/ (cwd ze znakiem / zastąpionym przez -) |
| `--format` |  | Format wyjściowy (tylko tsv / json; text / brief nieobsługiwane) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Uwzględnij wszystkie sesje w ~/.claude/projects/ (alternatywa dla --session-id) |
| `--no-human-message` | Pomijaj pole human_message (pusta komórka tsv, json null; struktura kolumn/pól bez zmian). Stosuj przy udostępnianiu/eksporcie wyników — wprowadzane przez ludzi treści mogą zawierać kod, sekrety lub tekst biznesowy. |


### x agent stat pricing

Wyświetl wbudowaną tabelę cen modeli (CNY/milion tokenów) do obliczania kosztów między sesjami przez agenta AI


- **Przykłady**:

Przykład: wyświetl tabelę cen jako TSV do użytku z awk lub jako referencję dla agenta AI

```sh
x agent stat pricing --format tsv
```

Przykład: wyświetl tabelę cen jako JSON

```sh
x agent stat pricing --format json
```

- **Użycie**:

```sh
x agent stat pricing [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--format` |  | Format wyjściowy |
