---
url: /pl/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[Alias skrótu] Równoważny `x agent job run`, uruchamia zadanie z predefiniowaną konfiguracją agenta


::: tip
Alias skrótu: `x agent run` jest skrótem dla `x agent job run`, w pełni równoważnym
:::

::: tip Różnica między run a exec:
- run: wymaga konfiguracji agent.md, dobre dla standaryzowanych, wielokrotnego użytku workflow


- exec: bezpośredni opis, dobre dla jednorazowych zadań eksploracyjnych



run obsługuje wszystkie parametry exec (--harness, --max-iterations itd.)
:::

::: tip Przykład formatu pliku agent.md:
```

# Role

You are a senior frontend developer.


# Rules

- Use TypeScript

- Follow React best practices

```



Obsługiwane pliki: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip Popularne kombinacje parametrów:
--yolo: automatycznie potwierdzać niebezpieczne operacje (np. usuwanie plików)



--skill: ładować dodatkowe umiejętności, np. `x agent run --skill python --skill docker ./agent.md "deploy"`



--goal: nadpisywać cel zadania z pliku konfiguracyjnego



--prompt: dodać prompt systemowy
:::


## Przykłady

Przykład: wykonaj zadanie standaryzowane z konfiguracją agent.md

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

Przykład: automatyczne wdrożenie w trybie yolo (bez potwierdzania niebezpiecznych operacji)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

Przykład: określone job-id + załadowane umiejętności, łatwe późniejsze śledzenie statusu

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

Przykład: ogranicz iteracje + tryb debugowania, szybko znajdź problemy

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

Przykład: konkretny harness + ciągła sesja do długich zadań

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Użycie

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku lub katalogu konfiguracyjnego agenta |
| `#n` | Dodatkowe argumenty/tekst opisu |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--skill` |  | Ładować dodatkowe umiejętności (można użyć wielokrotnie) |
| `--job-dir` |  | Ścieżka nadrzędna katalogu zapisów zadań |
| `--job-id` |  | ID zadania (domyślnie generowane automatycznie jako znacznik czasu, np. 260527_193035) |
| `--goal` |  | Nadpisać opis celu zadania |
| `--prompt` |  | Dodać prompt systemowy |
| `--exp` |  | Wstrzykiwać historyczne doświadczenia i lekcje (wpływa na decyzje AI) |
| `--harness` |  | Określić interfejs narzędzia AI |
| `--max-iterations` |  | Maksymalna liczba iteracji (zapobiega nieskończonym pętlom, domyślnie 100) |
| `--inrow` |  | Próg zatrzymania przy kolejnych brakach postępu (domyślnie 2) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--continuous` | Tryb ciągłej sesji (wszystkie iteracje współdzielą jedną sesję, zachowując pełny kontekst) |
| `--debug` | Wyświetlać dzienniki debugowania, przeglądać żądania wewnętrzne każdej iteracji |
