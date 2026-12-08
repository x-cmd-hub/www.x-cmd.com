---
url: /pl/mod/codex/cookbook-2.md
---

# `x codex ds` - Nie potrzebujesz konta ChatGPT! Podłączenie Codex do modelu AI DeepSeek bez żadnych barier

Seria DeepSeek V4 obsługuje teraz OpenAI Responses API, więc Codex może używać DeepSeek bezpośrednio jako modelu zaplecza. Jeśli doświadczasz problemów z dostępem, opóźnieniami lub kosztami przy modelu OpenAI, przejście na DeepSeek daje stabilniejszą i tańszą opcję.

## Uzyskaj API Key DeepSeek

::::ol
:::li Zarejestruj się i zaloguj na platformę DeepSeek
Odwiedź [platformę DeepSeek](https://platform.deepseek.com/api_keys), aby utworzyć konto.
:::

:::li Utwórz API key
Wygeneruj nowy klucz na stronie „API Keys". Zalecamy tworzenie osobnych kluczy dla różnych projektów, aby ułatwić zarządzanie i śledzenie zużycia.
:::
::::

## Uruchomienie Codex z DeepSeek

Po skonfigurowaniu klucza uruchom Codex za pomocą skrótu x-cmd.

::::ol
:::li Skonfiguruj DeepSeek w x-cmd
```bash
x deepseek init
# Albo ustaw ręcznie: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Uruchom Codex
```bash
x codex ds
```
:::
::::

Możesz też uruchomić go bezpośrednio przez zmienną środowiskową:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` domyślnie używa modelu `deepseek-v4-flash` i łączy się z punktem końcowym DeepSeek Responses API pod `https://api.deepseek.com`. Przepływ pracy agenta i interakcja w CLI są niemal identyczne jak w przypadku natywnego modelu ChatGPT.

## Czym to różni się od oficjalnego skryptu konfiguracyjnego DeepSeek?

Oficjalny przewodnik konfiguracji DeepSeek zwykle prosi o bezpośrednią edycję `~/.codex/config.toml` i `models.json`, zapisując wpisy modelu i dostawcy DeepSeek w konfiguracji globalnej. To działa, ale ma pewne wady:

- **Modyfikuje Twoją istniejącą konfigurację**: jeśli `~/.codex/config.toml` zawiera już własne `model`, `provider`, polityki zatwierdzania, MCP, hooki i tym podobne, bezpośrednia edycja może te ustawienia zepsuć.
- **Przełączanie modeli jest uciążliwe**: aby wrócić do OpenAI, trzeba znów edytować konfigurację.

`x codex ds` podchodzi do tego inaczej, używając argumentu `--config` w Codex do przekazania ustawień DeepSeek jako **nadpisań dotyczących wyłącznie bieżącego uruchomienia**:

- **Bez zmian w konfiguracji globalnej**: dotyczy tylko bieżącego procesu Codex; Twoje oryginalne `config.toml` i `models.json` pozostają nietknięte.
- **OpenAI i DeepSeek mogą działać razem**: normalne uruchomienie `x codex` nadal korzysta z konfiguracji OpenAI, a `x codex ds` tymczasowo przełącza się na DeepSeek.
