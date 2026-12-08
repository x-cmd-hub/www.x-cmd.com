---
url: /pl/mod/skill.md
---
# x skill

Zarządzaj Skills agentów, aby ulepszyć wykonywanie zadań przez LLM.



Skills to wielokrotnego użytku zdolności rozszerzające możliwości LLM w określonych zadaniach.

Ten moduł umożliwia przeglądanie, dodawanie, usuwanie i zarządzanie skills dla różnych agentów AI.


::: tip Szybki start:
1. Uruchom 'x skill lr', aby zobaczyć wszystkie dostępne skills
2. Uruchom 'x skill ls', aby zobaczyć aktywowane skills w bieżącym projekcie
3. Uruchom 'x skill suggest', aby otrzymać skills zalecane przez AI dla Twojego projektu
:::

::: tip Prefiksy źródeł skills:
- clawhub/*        — platforma Clawhub
- x-mod/*          — wbudowany moduł x-cmd
- &lt;author&gt;/&lt;name&gt;  — lista awesome, automatycznie z pamięci podręcznej (np. anthropics/pptx)
- URL GitHub       — instalacja bezpośrednio z repozytorium
:::

::: tip x-mod/* oznacza wbudowany moduł x-cmd.
Dokumentację uzyskasz poleceniem 'x &lt;mod&gt; --help'.

Aby zachować go między sesjami, zanotuj go w AGENTS.md.
:::

::: tip Katalogi skills agentów (gdy podano --agent):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     inne → .agents/skills/

Bez --agent instaluje się zarówno do .agents/skills/, jak i .claude/skills/.

Zakres globalny: ~/.&lt;agent&gt;/skills/

Można nadpisać opcją --skill-dir.
:::


## Przykłady

Przykład: wypisz wszystkie dostępne skills

```sh
x skill lr
```

Przykład: wypisz aktywowane skills w bieżącym projekcie

```sh
x skill ls
```

Przykład: automatycznie zastosuj skills zalecane przez AI

```sh
x skill suggest --auto
```

Przykład: dodaj skill pptx

```sh
x skill add anthropics/pptx
```

Przykład: dodaj skill pptx tylko dla agenta claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Przykład: dodaj wiele skills z repozytorium GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Przykład: usuń skill skill-creator z bieżącego projektu

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x skill ls-remote](/pl/mod/skill/ls-remote.md) | Wypisz wszystkie dostępne skills ze zdalnego repozytorium |
| [x skill ls](/pl/mod/skill/ls.md) | Wypisz aktywowane skills w bieżącym projekcie |
| [x skill info](/pl/mod/skill/info.md) | Pokaż informacje o indeksie wskazanej skill |
| [x skill cat](/pl/mod/skill/cat.md) | Pokaż pełną zawartość wskazanej skill |
| [x skill which](/pl/mod/skill/which.md) | Pokaż ścieżkę pliku wskazanej skill |
| [x skill update](/pl/mod/skill/update.md) | Zaktualizuj indeks danych skills |
| [x skill suggest](/pl/mod/skill/suggest.md) | Zalecaj odpowiednie skills na podstawie kontekstu projektu |
| [x skill dir](/pl/mod/skill/dir.md) | Podsumuj i wypisz wskazane katalogi skills |
| [x skill add](/pl/mod/skill/add.md) | Dodaj skill do bieżącego projektu (domyślnie instaluje się w .agents/skills/ i .claude/skills/) |
| [x skill rm](/pl/mod/skill/rm.md) | Usuń skill z bieżącego projektu |
