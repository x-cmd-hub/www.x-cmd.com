---
url: /pl/mod/codex.md
---
# x codex

codex to terminalowy asystent programowania oparty na sztucznej inteligencji, opracowany przez OpenAI.

Łączy się z API OpenAI, aby zrozumieć lokalną bazę kodu, wykonywać polecenia powłoki, generować poprawki i wspierać zadania programistyczne za pomocą promptów konwersacyjnych.

Dzięki obsłudze bezpiecznego wykonywania, strategiom zatwierdzania i kontekstowemu rozumieniu kodu codex poprawia środowisko pracy dewelopera, udostępniając potężne wsparcie AI bezpośrednio w terminalu.

Projekt: https://github.com/openai/codex

## Przykłady

Uruchom tryb czatu interaktywnego

```sh
x codex
```

Wygeneruj kod za pomocą polecenia w języku naturalnym

```sh
x codex e "用 Rust 实现冒泡排序"
```

Wykonaj polecenie opisane w języku naturalnym

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Zaloguj się do Codexa za pomocą wskazanego klucza API

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Uruchom Codexa z określonym modelem

```sh
x codex --model gpt-4.1
```

Uruchom wygenerowane polecenia w piaskownicy tylko do odczytu

```sh
x codex --sandbox read-only
```

Włącz tryb pełnej automatyki (o prośbę o zgodę pytaj tylko przy błędzie)

```sh
x codex --full-auto
```

Włącz wyszukiwanie w sieci i wyszukaj najnowsze asynchroniczne biblioteki Rust

```sh
x codex --search "最新的 Rust async 库"
```

Wstrzyknąć mechanizm skill do środowiska Codex na poziomie użytkownika

```sh
x codex skill
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x codex deepseek](/pl/mod/codex/deepseek.md) | Uruchom codex i połącz się z modelem DeepSeek. |
| [x codex kimi](/pl/mod/codex/kimi.md) | Uruchom codex i połącz się z modelem kimi k2. |
| [x codex zhipu](/pl/mod/codex/zhipu.md) | Uruchom codex i połącz się z modelem zhipu. |
| [x codex minimax](/pl/mod/codex/minimax.md) | Uruchom codex i połącz się z modelem MiniMax. |
| [x codex doubao](/pl/mod/codex/doubao.md) | Uruchom codex i połącz się z modelem doubao. |
| [x codex skill](/pl/mod/codex/skill.md) | Zarządzaj mechanizmem skill na poziomie użytkownika w Codex |
