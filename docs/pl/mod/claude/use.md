---
url: /pl/mod/claude/use.md
---
# x claude use

Skonfiguruj claude-code do użycia wskazanego zewnętrznego dostawcy modeli


::: tip Użyj polecenia `use`, aby przełączyć claude-code na dostawcę modeli innej firmy (np. DeepSeek, Kimi itd.).
To polecenie modyfikuje ~/.claude/settings.json, aby ustawić odpowiednie zmienne środowiskowe.

Obsługiwani dostawcy: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Wybierz właściwe podejście:
- Do użycia na żądanie z różnymi modelami używaj poleceń takich jak `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) itp. Polecenia te pobierają api key z odpowiedniego modułu i uruchamiają claude-code bezpośrednio
- Jeśli polecenie `claude` ma zawsze używać określonego dostawcy (np. zawsze Zhipu glm przy uruchamianiu `claude`), użyj `x claude use glm`, które zapisuje konfigurację do ~/.claude/settings.json
- Jeśli chcesz użyć określonego dostawcy tylko dla bieżącego projektu, użyj `x claude use --project glm`, które zapisuje konfigurację do .claude/settings.local.json w bieżącym projekcie
:::


## Przykłady

Skonfiguruj claude-code do używania modelu DeepSeek V4 (globalnie)

```sh
x claude use ds
```

Użyj modelu Zhipu glm dla bieżącego projektu (tylko na poziomie projektu)

```sh
x claude use --project glm
```

Użyj modelu MiniMax w bieżącym projekcie (tylko na poziomie projektu)

```sh
x claude use --project mm
```

Skonfiguruj claude-code do korzystania z Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Skonfiguruj claude-code do użycia lokalnej usługi ollama z modelem gpt-oss:20b

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Użycie

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa dostawcy modeli<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | URL własnego punktu końcowego API |
| `#3` | Klucz API |
| `#4` | Nazwa modelu |
| `#5` | Nazwa szybkiego modelu (opcjonalnie, domyślnie nazwa modelu) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--project`, `-p` | Zapisz konfigurację do ustawień poziomu projektu settings.local.json (.claude/settings.local.json) zamiast globalnych |
