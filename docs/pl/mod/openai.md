---
url: /pl/mod/openai.md
---
# x openai

Integruje API OpenAI, zapewniając potężne możliwości AI, takie jak rozmowy z ChatGPT, generowanie tekstu, tworzenie obrazów, konwersja mowy i nie tylko


::: tip
- Pobierz klucz API OpenAI: https://platform.openai.com/api-keys
- Szybka inicjalizacja konfiguracji: uruchom `x openai init` w trybie interaktywnym; konfiguracja zostanie zapisana lokalnie
- Bezpośrednie dodanie klucza API: uruchom `x openai --cfg apikey=<apikey>`
:::


## Przykłady

Generuj komunikaty commitów Git za pomocą OpenAI

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Przetłumacz zawartość plików na chiński za pomocą OpenAI

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Przetłumacz zawartość plików na chiński

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Wygeneruj obraz psa

```sh
x openai image create --prompt "a dog"
```

Zamiana tekstu na mowę

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Wprowadzenie



Moduł openai to narzędzie wiersza poleceń opracowane przez x-cmd do interakcji z modelami OpenAI.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openai init](/pl/mod/openai/init.md) | Interaktywna inicjalizacja konfiguracji |
| [x openai --cfg](/pl/mod/openai/--cfg.md) | Zarządzanie elementami konfiguracji, takimi jak klucz API, domyślny proxy i inne |
| [x openai --cur](/pl/mod/openai/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x openai chat](/pl/mod/openai/chat.md) | Czatuj z OpenAI |
| [x openai audio](/pl/mod/openai/audio.md) | Konwertuj mowę na tekst i tekst na mowę |
| [x openai image](/pl/mod/openai/image.md) | Generuj obrazy |
| [x openai finetuning](/pl/mod/openai/finetuning.md) | Zarządzanie dostrajaniem |
| [x openai embedding](/pl/mod/openai/embedding.md) | Wektoryzacja tekstu |
| [x openai model](/pl/mod/openai/model.md) | Pobierz informacje o modelu |
