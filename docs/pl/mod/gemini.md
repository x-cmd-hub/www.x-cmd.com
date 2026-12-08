---
url: /pl/mod/gemini.md
---
# x gemini

Używaj modeli Gemini AI


::: tip
- Pobierz klucz API Gemini: https://aistudio.google.com/app/api-keys
- W środowisku interaktywnym użyj `x gemini init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x gemini --cfg apikey=<apikey>`, aby dodać token dostępu.
- Można go szybko użyć za pomocą polecenia @gemini
- Uwaga: moduł gemini w x-cmd (w tym @gemini) opiera się na Gemini API, a nie na oficjalnym gemini-cli od Google. Aby użyć oficjalnego CLI, uruchom `x env use gemini-cli`, a następnie użyj polecenia `gemini`
:::


## Przykłady

Generuj komunikaty commitów Git

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Przetłumacz zawartość pliku na chiński (za pomocą aliasu)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Prześlij obraz do AI i wygeneruj treść (za pomocą aliasu)

```sh
@gemini --file pic.jpg  what is it
```

Przetłumacz zawartość pliku na chiński

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Oblicz liczbę zużytych tokenów

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

Wypisz wszystkie modele

```sh
x gemini model ls
```

Czat na podstawie treści Wikipedii o CentOS

```sh
x wkp extract CentOS | @gemini
```
## Wprowadzenie

Moduł Gemini to narzędzie wiersza poleceń dla dużego modelu Gemini firmy Google, sterowane przez x-cmd, działające przede wszystkim na posix shell, awk i curl.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gemini init](/pl/mod/gemini/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x gemini --cfg](/pl/mod/gemini/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey itp. |
| [x gemini --cur](/pl/mod/gemini/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x gemini model](/pl/mod/gemini/model.md) | Pobierz informacje o modelu |
| [x gemini chat](/pl/mod/gemini/chat.md) | Czat z gemini |
| [x gemini gg](/pl/mod/gemini/gg.md) | Wywołaj narzędzie Wyszukiwania Google w Gemini AI, domyślnie nie wypisując adresu źródła wyników wyszukiwania |
| [x gemini cli](/pl/mod/gemini/cli.md) | Korzystanie z oficjalnie wydanej przez Google Gemini CLI |
