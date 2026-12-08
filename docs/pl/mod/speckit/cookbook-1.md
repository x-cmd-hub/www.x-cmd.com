---
url: /pl/mod/speckit/cookbook-1.md
---

# x speckit: niech specyfikacje sterują AI, sprawnie buduj oprogramowanie wysokiej jakości

Spec kit to otwartoźródłowy zestaw narzędzi, który ma pomóc deweloperom budować oprogramowanie wysokiej jakości szybciej dzięki metodologii "Spec-Driven Development" (SDD). W tradycyjnych modelach rozwoju rdzeniem jest kod, a specyfikacje często odkłada się na później, po rozpoczęciu pisania kodu. Spec kit zmienia ten układ, wynosząc "specyfikacje" do rangi wykonywalnych artefaktów rdzeniowych, z których można bezpośrednio generować działające implementacje. Dzięki temu deweloperzy mogą bardziej skupić się na scenariuszach produktu i przewidywalnych wynikach, zamiast pisać każdą linijkę kodu od zera.

x speckit to inteligentna warstwa rozszerzeń dla Spec kit. Automatycznie wykrywa, czy masz zainstalowany Spec kit, a jeśli nie, na podstawie twojego środowiska pobiera go i instaluje.

## Inicjalizacja projektu

Aby utworzyć nowy projekt, uruchom polecenie `init`:

```bash
x speckit init <project_name>
```

Podstaw `<project_name>` nazwą swojego projektu, a Spec kit poprowadzi cię przez wybór agentów AI. Możesz też pominąć nazwę projektu i zainicjować go bezpośrednio w bieżącym katalogu:

```bash
x speckit init
```

Po inicjalizacji projektu powstaną katalogi takie jak `.specify/`, `templates/`, `specs/`, `scripts/` i powiązane szablony. Szablony te automatycznie wstrzykną zestaw poleceń slash `/speckit.*` dla narzędzi AI.

## Interakcja z agentem AI

Po uruchomieniu agenta AI w katalogu projektu możesz prowadzić narzędzia AI w rozwoju sterowanym specyfikacją za pomocą poleceń `/speckit.*`.

### Ustaw reguły projektu

To punkt wyjścia całego procesu, służący do ustalenia nienaruszalnych, globalnych zasad i ograniczeń projektu.

- **Polecenie**: `/speckit.constitution`
- **Cel**: zdefiniowanie "praw" obowiązujących w zakresie projektu — zasad, których LLM musi przestrzegać w każdych okolicznościach. Na przykład ograniczenia stosu technologicznego, zarządzanie zależnościami, formaty plików i inne.
- **Przykładowy prompt**:

    ```bash
    /speckit.constitution To osobista strona blogowa, która powinna pozostać lekka i szybka.
    Cała treść artykułów musi być pisana w formacie Markdown.
    Konfiguracja strony lub metadane (takie jak tagi, kategorie) powinny być przechowywane w formacie JSON.
    Duże frameworki front-endowe (takie jak React, Vue) nie powinny być wprowadzane; postaw na natywnym HTML, CSS i JavaScript.
    ```

- **Wynik**: generuje plik `constitution.md` w katalogu `.specify/memory/` zawierający zestaw zasad rdzeniowych.

### Przekaż wymagania projektu

Na bazie konstytucji zaczynamy szczegółowo opisywać wymagania funkcjonalne projektu.

- **Polecenie**: `/speckit.specify`
- **Cel**: na podstawie opisu w języku naturalnym dostarczonego przez użytkownika wygenerowanie ustrukturyzowanego dokumentu specyfikacji zawierającego user stories, wymagania funkcjonalne, kryteria sukcesu i inne. Dokument koncentruje się wyłącznie na funkcjonalności, bez zajmowania się implementacją techniczną.
- **Przykładowy prompt**:

    ```bash
    /speckit.specify Chcę stworzyć osobistą stronę blogową.
    Strona główna powinna wyświetlać 10 najnowszych artykułów w formie listy, a każdy artykuł powinien pokazywać tytuł, streszczenie i datę publikacji.
    Artykuły muszą obsługiwać tagi, aby ułatwić kategoryzację i filtrowanie.
    Styl projektu powinien być czysty i nowoczesny, z jasnym motywem, z naciskiem na komfort czytania.
    Kliknięcie tytułu artykułu powinno przechodzić do strony z pełnym tekstem, a na dole strony powinny wyświetlać się rekomendacje artykułów o tych samych tagach.
    ```

- **Wynik**: generuje plik `spec.md` jako podstawę wszystkich kolejnych kroków; tworzy też plik `checklists/requirements.md`.

### Określ szczegóły techniczne

Gdy wymagania funkcjonalne są jasne, można zaplanować szczegóły implementacji technicznej.

- **Polecenie**: `/speckit.plan`
- **Cel**: na podstawie `spec.md` i wskazanego przez użytkownika kierunku technicznego wygenerowanie szczegółowego planu technicznego. Obejmuje on wybór technologii, strukturę plików, modele danych, kontrakty API i inne.
- **Przykładowy prompt**:

    ```bash
    /speckit.plan Do zbudowania tej statycznej strony użyjemy prostego skryptu w Node.js.
    Artykuły będą przechowywane jako pliki Markdown w katalogu `content/posts/`.
    Napisz dziesięć artykułów w tematyce analizy kodu źródłowego projektu yazi, na potrzeby testów.
    Skrypt budujący musi umieć odczytywać pliki Markdown i zamieniać je na HTML.
    Wygenerowane pliki statyczne (HTML, CSS, JS) trafią do katalogu `dist/` gotowe do bezpośredniego wdrożenia.
    ```

- **Wynik**: generuje `plan.md`, `research.md`, `data-model.md` oraz `contracts/README.md`, precyzyjnie rozwijając plan implementacji technicznej.

### Wygeneruj zadania

Rozbij wielki plan na konkretne zadania, które LLM może wykonywać krok po kroku.

- **Polecenie**: `/speckit.tasks`
- **Cel**: połączenie wszystkich informacji z `constitution`, `spec.md` i `plan.md` w uporządkowaną, wykonywalną listę zadań. To bezpośredni zestaw instrukcji dla LLM, aby zaimplementować projekt.
- **Wynik**: generuje plik `tasks.md`, w którym zadania są pogrupowane i posortowane według user stories, co zapewnia logiczną kolejność implementacji.

### Implementacja

Wszystkie przygotowania są gotowe; rozpoczyna się ostatni etap — pisanie kodu.

- **Polecenie**: `/speckit.implement`
- **Cel**: nakazanie LLM ścisłego przestrzegania listy zadań z `tasks.md`, generowania i modyfikowania kodu krok po kroku aż do ukończenia całego projektu.
- **Wynik**: pliki źródłowe projektu.
