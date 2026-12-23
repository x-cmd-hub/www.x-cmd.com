---
url: /pl/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

Integruje x-cmd z Claude, Codex, Cursor, Kimi i innymi narzędziami AI.



Dwa tryby działania:
1. request - Jednorazowe szybkie wywołania, odpowiednie do prostych pytań i odpowiedzi
2. job - Długoterminowe iteracyjne wykonywanie zadań z automatycznym planowaniem i wykonaniem do ukończenia


::: tip
Przy pierwszym użyciu najpierw uruchom `x agent setup`, aby zainicjować, a potem `x agent --cfg zero_harness=claude`, aby ustawić domyślne narzędzie AI
:::

::: tip Szybki start:
1. `x agent request "Explain this code"` —— Jednorazowe pytanie i odpowiedź
2. `x agent run "Add unit tests"` —— Automatyczna iteracja do ukończenia
3. `x agent run ./agent.md "Fix the bug"` —— Uruchomienie z predefiniowaną konfiguracją
:::

::: tip Harness to interfejs wywołania narzędzia AI. Popularne opcje:
- claude —— Claude Code (najbardziej rozbudowany, zalecany)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + model DeepSeek
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— open-source'owe narzędzie wielomodelowe

Pełną listę znajdziesz w podpowiedzi `x agent --cfg`
:::

::: tip Dane zadań job są domyślnie zapisywane w `~/.x-cmd/data/agent/job/`, po jednym katalogu na zadanie (nazwanym znacznikiem czasu)
Użyj `--job-id`, aby odwoływać się do tego samego zadania w różnych poleceniach, np.:



`x agent run --job-id mytask ./agent.md "do it"`, a potem `x agent job status --job-id mytask`
:::

::: tip `tdown` to skrót od `teardown` — oznacza demontaż / usunięcie konfiguracji.
Cofa to, co zrobił `setup`: usuwa zainstalowane przez `setup` prompty x-cmd i dowiązania symboliczne skill0.
:::

::: tip claude-code wymaga wersji 2.1.41+ dla podpolecenia `claude auth`
Aktualizacja: `x env use claude-code` lub `npm install -g @anthropic-ai/claude-code`
:::


## Przykłady

Przykład: inicjalizacja i wybór domyślnego narzędzia AI

```sh
x agent init
```

Przykład: pierwsza konfiguracja narzędzia AI

```sh
x agent setup
```

Przykład: ustaw Claude jako domyślne narzędzie

```sh
x agent --cfg zero_harness=claude
```

Przykład: jednorazowe pytanie i odpowiedź z AI

```sh
x agent request "Explain this code"
```

Przykład: utwórz i wykonaj zadanie długoterminowe

```sh
x agent run "Add unit tests"
```

Przykład: wykonaj zadanie standaryzowane z konfiguracją

```sh
x agent run ./agent.md "Fix the bug"
```

Przykład: uruchom interaktywny czat z AI w workspace

```sh
x agent chat --workspace ./myproject
```

Przykład: sprawdź stan zadania (format YAML)

```sh
x agent job status --job-id mytask --yml
```

Przykład: przeanalizuj dziennik sesji Claude Code i wyodrębnij statystyki kosztów i efektywności na turę

```sh
x agent stat parse claude --session-id <uuid>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x agent init](/pl/mod/agent/init.md) | Zainicjuj konfigurację agenta, interaktywnie wybierz i ustaw domyślne narzędzie AI |
| [x agent setup](/pl/mod/agent/setup.md) | Skonfiguruj jednym kliknięciem wszystkie główne narzędzia AI, automatycznie instaluj prompty i umiejętności x-cmd |
| [x agent tdown](/pl/mod/agent/tdown.md) | Zdemontuj konfigurację setup (teardown), usuń prompty x-cmd i dowiązania symboliczne skill0 |
| [x agent unify](/pl/mod/agent/unify.md) | Scal rozproszone konfiguracje narzędzi AI w ujednolicony ~/AGENTS.md |
| [x agent request](/pl/mod/agent/request.md) | Jednorazowe proste zadanie AI bez interakcji — po wysłaniu promptu automatycznie uruchamia polecenia, edytuje pliki i kończy działanie |
| [x agent chat](/pl/mod/agent/chat.md) | Uruchom interaktywną rozmowę z AI z ponownym użyciem sesji i powiązaniem workspace |
| [x agent --cfg](/pl/mod/agent/--cfg.md) | Konfiguracja trwała (zapisywana do pliku, obowiązuje między sesjami powłoki) |
| [x agent --cur](/pl/mod/agent/--cur.md) | Konfiguracja tymczasowa (tylko dla bieżącej sesji powłoki, nie zapisywana do pliku) |
| [x agent run](/pl/mod/agent/run.md) | [Alias skrótu] Równoważny `x agent job run`, uruchamia zadanie z predefiniowaną konfiguracją agenta |
| [x agent isready](/pl/mod/agent/isready.md) | Sprawdź, czy agent ukończył inicjalizację |
| [x agent job](/pl/mod/agent/job.md) | Zarządzaj długoterminowymi zadaniami iteracyjnymi (tworzenie, wykonywanie, monitorowanie, zatrzymywanie) |
| [x agent stat](/pl/mod/agent/stat.md) | [Eksperymentalne] Wyodrębnia statystyki kosztów i efektywności na turę z dzienników sesji agentów AI |
| [x agent classify](/pl/mod/agent/classify.md) | Klasyfikuje treść do predefiniowanych kategorii za pomocą LLM (--category definiuje kandydatów, argument pozycyjny `-` czyta stdin) |
