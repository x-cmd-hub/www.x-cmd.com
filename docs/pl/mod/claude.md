---
url: /pl/mod/claude.md
---
# x claude

claude-code to terminalowy agent programistyczny AI opracowany przez Anthropic.

Napędzany modelami Claude Opus lub Sonnet umożliwia semantyczne wyszukiwanie w bazie kodu, generowanie patchy, wykonywanie poleceń i operacje Git za pomocą języka naturalnego.

Obsługuje przepływy pracy z subagentami do zadań równoległych i zwiększa produktywność deweloperów wprost z wiersza poleceń.

Projekt: https://github.com/anthropics/claude-code


::: tip x-cmd oferuje kilka sposobów uruchamiania claude-code z modelami zewnętrznymi:
- Na żądanie: użyj poleceń takich jak `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter), aby pobrać klucz API z odpowiedniego modułu i uruchomić claude-code bezpośrednio
- Konfiguracja globalna: użyj `x claude use glm`, aby zapisać konfigurację w ~/.claude/settings.json, po czym bezpośrednie uruchomienie `claude` użyje tego modelu
- Konfiguracja projektu: użyj `x claude use --project glm`, aby zapisać konfigurację w .claude/settings.local.json bieżącego projektu, wpływając tylko na niego
:::


## Przykłady

Używaj Claude Code

```sh
x claude
```

Uruchom aplikację FZF do interaktywnego przeglądania i zarządzania sesjami lokalnymi

```sh
x claude sess
```

Usuń automatyczny podpis współautora Claude Code z commitów

```sh
x claude attribution rm
```

Skonfiguruj pasek stanu Claude Code z motywem el (domyślny)

```sh
x claude stl setup
```

Pokaż zużycie tokenów i koszty z ostatnich 7 dni

```sh
x claude usage
```

Uruchom claude-code i połącz się z modelem DeepSeek V4.

```sh
x claude ds
```

Skonfiguruj claude-code do korzystania z MiniMax Coding Plan

```sh
x claude use minimax
```

Skonfiguruj claude-code do korzystania z Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Użycie

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yolo` | Automatycznie zatwierdzaj wszystkie operacje (alias dla --dangerously-skip-permissions) |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claude use](/pl/mod/claude/use.md) | Skonfiguruj claude-code do użycia wskazanego zewnętrznego dostawcy modeli |
| [x claude unuse](/pl/mod/claude/unuse.md) | Usuń z claude-code konfigurację dostawcy modeli innej firmy i wróć do domyślnego API Anthropic |
| [x claude openrouter](/pl/mod/claude/openrouter.md) | Uruchom claude-code i uzyskuj dostęp do modeli AI przez OpenRouter |
| [x claude deepseek](/pl/mod/claude/deepseek.md) | Uruchom claude-code i połącz się z modelem DeepSeek. |
| [x claude kimi](/pl/mod/claude/kimi.md) | Uruchom claude-code i połącz się z modelem kimi. |
| [x claude moonshot](/pl/mod/claude/moonshot.md) | Uruchom claude-code i połącz się z modelem Moonshot AI. |
| [x claude zhipu](/pl/mod/claude/zhipu.md) | Uruchom claude-code i połącz się z modelem zhipu. |
| [x claude siliconflow](/pl/mod/claude/siliconflow.md) | Uruchom claude-code i połącz się z modelem API SiliconCloud. |
| [x claude doubao](/pl/mod/claude/doubao.md) | Uruchom claude-code i połącz się z modelem doubao. |
| [x claude ali](/pl/mod/claude/ali.md) | Uruchom claude-code i połącz się z modelem Aliyun Bailian. |
| [x claude baidu](/pl/mod/claude/baidu.md) | Uruchom claude-code i połącz się z modelem Baidu Qianfan. |
| [x claude tencent](/pl/mod/claude/tencent.md) | Uruchom claude-code i połącz się z modelem Tencent Cloud. |
| [x claude mthreads](/pl/mod/claude/mthreads.md) | Uruchom claude-code i połącz się z modelem MOORE THREADS. |
| [x claude minimax](/pl/mod/claude/minimax.md) | Uruchom claude-code i połącz się z modelem MiniMax. |
| [x claude skill](/pl/mod/claude/skill.md) | Zarządzaj Skill dla Claude |
| [x claude statusline](/pl/mod/claude/statusline.md) | Zarządzaj komponentem paska stanu dla Claude Code (odpowiednik `x theme statusline`) |
| [x claude usage](/pl/mod/claude/usage.md) | Przeanalizuj zużycie tokenów i koszty |
| [x claude session](/pl/mod/claude/session.md) | Zarządzaj lokalnymi sesjami Claude Code |
| [x claude create](/pl/mod/claude/create.md) | Zainicjuj tworzenie wtyczek, skilli, hooków itd. dla Claude Code |
| [x claude setting](/pl/mod/claude/setting.md) | Zarządzaj plikiem konfiguracji ustawień lokalnych Claude Code |
| [x claude attribution](/pl/mod/claude/attribution.md) | Zarządzaj konfiguracją atrybucji treści generowanych przez AI |
