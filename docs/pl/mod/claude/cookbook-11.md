---
url: /pl/mod/claude/cookbook-11.md
---

# Samouczek przełączenia Claude Code na model Gemini 3.0 - przewodnik konfiguracji x claude router

::: warning Ważna uwaga
**claude-code-router nie działa już.** Claude Code zmienił wewnętrzną logikę uwierzytelniania w wersji 2.x, ale claude-code-router nie został do niej dostosowany. Ostatnia aktualizacja kodu projektu miała miejsce 2026-01-06 i wygląda na to, że projekt został porzucony.

Szczegóły znajdziesz w [Issue claude-code-router na GitHubie](https://github.com/musistudio/claude-code-router/issues).
:::

**`x claude router`** integruje [claude-code-router](https://github.com/musistudio/claude-code-router), dzięki czemu Claude Code nie jest już ograniczony do modeli Anthropic, ale może łączyć się z Gemini 3.0.

## Krok 1: Uzyskaj API Key Gemini

Aby wypróbować Gemini 3.0, potrzebujesz najpierw klucza:

1.  Odwiedź [Google AI Studio Platform](https://aistudio.google.com/app/api-keys) i zaloguj się kontem Google.
2.  Kliknij **„Get API key"**, aby utworzyć klucz.
    *   *Google udostępnia bezpłatny pakiet dla serii Gemini, wystarczający na potrzeby większości indywidualnych deweloperów.*
    *   *Obecnie w API Gemini nie ma bezpłatnego pakietu dla gemini-3-pro-preview. Aby dalej korzystać z Gemini 3.0, musisz przejść na płatne konto Google.*

## Krok 2: Skonfiguruj strategię routingu

Po uzyskaniu API Key wykonaj poniższe kroki, aby dokończyć konfigurację.

```bash
# 1. Skonfiguruj API key Gemini
x gemini init
# API Key Gemini możesz też skonfigurować przez x-cmd -> x gemini --cfg apikey="<your_api>"

# 2. Skonfiguruj claude code, aby używał modelu Gemini 3.0
x claude router setup --gemini gemini-3-pro-preview
```

## Krok 3: Uruchom Claude Code!

Wszystko gotowe, czas na poznanie możliwości „najpotężniejszego na Ziemi".

```bash
# Uruchom! Niech Gemini 3.0 oficjalnie przejmie Twój Claude Code
x claude router code
```
