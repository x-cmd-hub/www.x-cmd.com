---
url: /pl/mod/jina.md
---
# x jina

CLI dla jina.ai, zapewnia funkcje pobierania zawartości stron, generowania danych wektorowych itp.


::: tip
- Pobierz klucz API jina: https://jina.ai/embeddings/#apiform
- W środowisku interaktywnym użyj `x jina init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x jina --cfg apikey=<apikey>`, aby dodać klucz API.
:::


## Przykłady

Pobierz zawartość strony x-cmd i zwróć ją w formacie Markdown; skrót od 'x jina reader https://x-cmd.com'

```sh
x jina https://x-cmd.com
```

Pobierz zawartość strony x-cmd i zwróć ją w formacie HTML

```sh
x jina reader --html https://x-cmd.com
```

Wypisz wszystkie modele embeddingu

```sh
x jina embed model ls
```

Wygeneruj dane wektorowe dla ciągu 'how are you'

```sh
x jina embed generate how are you
```

Wygeneruj dane wektorowe dla ciągu 'license file'

```sh
x jina embed generate --file ./license
```

Wygeneruj dane wektorowe dla ciągu "how are you" metodą strumieniową

```sh
echo how are you | x jina embed generate -
```

Podziel plik LICENSE separatorem '\n' i znajdź trzy zdania najbardziej podobne do reprezentacji wektorowej 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Sprawdzić, który z plików a i b jest najbardziej podobny do treści 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

Wypisz wszystkie modele rerankera

```sh
x jina reranker model ls
```
## Wprowadzenie

Na podstawie interfejsu firmy jina.ai moduł Jina udostępnia przede wszystkim następujące funkcje:


- Czytnik stron internetowych
- Osadzanie tekstu
- Ponowne rankowanie informacji



## Kluczowe możliwości

Dzięki funkcji Czytnika modułu Jina umożliwiamy dużym modelom AI wygodne pobieranie treści stron internetowych w czasie rzeczywistym.

Niezależnie od tego, czy to modele lokalne, takie jak llmf i ollama, czy modele w chmurze, takie jak ChatGPT, Kimi i Gemini, wszystkie mogą pobierać treści stron internetowych i przetwarzać je w czasie rzeczywistym.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x jina init](/pl/mod/jina/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x jina --cfg](/pl/mod/jina/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey, itp. |
| [x jina embedding](/pl/mod/jina/embedding.md) | Reprezentowanie znaczenia tekstu za pomocą wektorów |
| [x jina reranker](/pl/mod/jina/reranker.md) | Wygeneruj dane rerankera |
| [x jina reader](/pl/mod/jina/reader.md) | Pobierz dane witryny |
| [x jina search](/pl/mod/jina/search.md) | Wyszukaj zapytanie w sieci i zwróć pięć najlepszych wyników |
