---
url: /pl/mod/ask.md
---
# x ask

Wyślij zapytanie do AI i otrzymaj odpowiedź.



Cechy:
- Odfiltrowuje zbędne wyjaśnienia i rozumowanie, zwracając tylko czysty wynik
- Obsługuje generowanie kodu, przetwarzanie tekstu, pytania i odpowiedzi oraz więcej


::: tip Najlepsze praktyki:
1. Pisz konkretnie, aby uzyskać bezpośrednie wyniki
2. Określ język programowania, gdy prosisz o kod
3. Przy niepowodzeniu zwraca niezerowy kod wyjścia, przyjazne dla skryptów
:::


## Przykłady

Przykład: poproś AI o wyjaśnienie

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

Przykład: wygeneruj kod w Pythonie

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

Przykład: wygeneruj wiadomość w formacie Conventional Commits

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

Przykład: przetłumacz tekst i wypisz tylko tłumaczenie

```sh
x ask "Translate 'hello world' into French, output translation only"
```

Przykład: podsumuj długi tekst w punktach

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Użycie

```sh
x ask
```