---
url: /pl/mod/xq/cookbook-1.md
---

# xq - Szwajcarski scyzoryk do XML-a i HTML-a

Pracując z danymi XML i HTML, często zderzasz się z nieuporządkowanym formatowaniem i trudnością w wydobyciu konkretnych informacji. xq — to potężne narzędzie wiersza poleceń — jest jak szwajcarski scyzoryk, który ułatwia radzenie sobie z różnymi wyzwaniami! Potrafi uporządkować chaotyczny kod, precyzyjnie wydobyć potrzebne dane, a nawet przekonwertować je do wygodnego formatu JSON.

Moduł `x xq` automatycznie przygotowuje narzędzie xq i zapewnia wygodne funkcje, takie jak interaktywny repl.

## Formatowanie XML-a i HTML-a: czytelny kod

Jedną z najczęściej chwalonych funkcji xq jest jego potężne formatowanie. Potrafi zamienić chaotyczny kod XML i HTML w dobrze zorganizowane struktury, poprawiając czytelność i łatwość utrzymania.

**Formatowanie plików XML:**

Wystarczy jedno proste polecenie:

```bash
x xq <your-xml-file-path>
```

Zamień `<your-xml-file-path>` na właściwą ścieżkę do swojego pliku XML. xq automatycznie sformatuje kod XML i wyświetli go w czytelnej postaci.

**Formatowanie plików HTML:**

Dla plików HTML wystarczy dodać parametr `-m`:

```bash
x xq -m <your-html-file-path>
```

Podobnie zamień `<your-html-file-path>` na właściwą ścieżkę do swojego pliku HTML.

**Przetwarzanie danych XML z potoku:**

Jeśli Twoje dane XML pochodzą z potoku, na przykład:

```bash
x html testdata 301 | x xq
```

xq poradzi sobie z tym bez problemu, formatując wprost dane XML wypisane z potoku.

## XPath i selektory CSS: precyzyjne wydobywanie danych

Prawdziwa siła xq tkwi w jego możliwościach wydobywania danych. Za pomocą selektorów XPath i CSS wyciągniesz docelowe dane z chirurgiczną precyzją.

**Selektory XPath:**

- Wyciągnij zawartość tekstową wszystkich węzłów o nazwie „body”:

```bash
x html testdata 301 | x xq -x "//body"
```

- Wyciągnij wartość atrybutu „code” ze wszystkich węzłów „h1”:

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**Selektory CSS:**

- Wyciągnij zawartość selektorem CSS „body > center”:

```bash
x html testdata 301 | x xq -q "body > center"
```

- Wyciągnij wartość atrybutu „attr” z węzłów pasujących do selektora CSS „head > center”:

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- Wyciągnij zawartość węzła „head” razem z tagami:

```bash
x html testdata 301 | x xq -n -q "head"
```

## Wyjście JSON: bezproblemowa integracja z innymi narzędziami

xq nie tylko wyciąga dane, ale też konwertuje je na format JSON, co umożliwia bezproblemową integrację z innymi narzędziami i przepływami pracy.

```bash
x html testdata 301 | x xq -j
```

To polecenie konwertuje przetworzone dane XML/HTML na strukturę JSON. Format wyjścia JSON możesz dopasować opcjami takimi jak `--compact` i `-d` (ustawia maksymalną głębokość).

## Opcje zaawansowane: precyzyjne sterowanie

xq udostępnia też kilka opcji zaawansowanych, dzięki którym precyzyjniej kontrolujesz jego zachowanie:

- `-c|--color`: włącz kolorowe wyjście, aby wyniki były bardziej wyraziste.
- `--no-color`: wyłącz kolorowe wyjście.
- `--indent <number>`: ustaw liczbę spacji wcięcia, aby kontrolować układ kodu.
- `--tab`: używaj tabulatorów do wcięć.
- `-e|--extract <selector>`: wyciągnij pojedynczy węzeł, aby precyzyjniej wskazać dane.

::: tip
xq obsługuje selektory XPath i CSS, co pozwala precyzyjnie wydobywać dane z XML/HTML
:::

## Podsumowanie: pożegnij się z problemami z przetwarzaniem XML/HTML

xq to potężne, elastyczne i łatwe w użyciu narzędzie do przetwarzania XML-a i HTML-a. Łączy w sobie formatowanie, wydobywanie danych i konwersję do JSON, dzięki czemu staje się nieodzownym asystentem każdego dewelopera i analityka danych. Wypróbuj teraz te przykłady, odkryj więcej funkcji xq i pożegnij się z kłopotami przy przetwarzaniu XML/HTML!
