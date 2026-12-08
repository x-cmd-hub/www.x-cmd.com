---
url: /pl/mod/claude/cookbook-7.md
---

# Narzędzie do dostosowywania motywu paska stanu Claude Code - x claude stl z ponad 70 schematami kolorów

Polecenie `x claude stl` pozwala sterować paskiem stanu na dole interfejsu terminala Claude Code, tworząc własne, wciągające środowisko pracy z Claude Code.

- 📊 Przegląd informacji: pasek stanu to nie tylko dekoracja, lecz pulpit. Może wyświetlać w czasie rzeczywistym bieżący model, zużycie tokenów, ścieżkę roboczą i stan kontekstu, dając Ci przejrzysty obraz informacji o środowisku podczas programowania.
- 🎨 Definicja stylu: uwolnij się z domyślnego interfejsu. Przełączając się między różnymi motywami kolorystycznymi takimi jak el, ice, dracula, dopasuj Claude Code do schematu kolorów swojego terminala.
- 🚀 Szybkie przełączanie: bez żmudnych plików konfiguracyjnych — jedno polecenie pozwala swobodnie przełączać się między różnymi układami i stylami, spełniając wymagania estetyczne w różnych sytuacjach.

## Motyw domyślny (el)

Jeśli chcesz używać domyślnego stylu motywu el (Elegant), wystarczy uruchomić polecenie konfigurujące. To zwykle zalecany sposób konfiguracji na początek.

```bash
x claude stl setup
```

![1](/pl/image/mod/claude.5_1.webp)

## Więcej motywów

`x claude stl` obsługuje wiele popularnych schematów kolorów. Parametr `--theme` pozwala wskazać preferowany motyw.

### Motyw Ice

Dla użytkowników, którzy lubią świeży, chłodny interfejs.

```bash
x claude stl setup --theme ice
```

![2](/pl/image/mod/claude.5_2.webp)

### Motyw Dracula

Klasyczny ciemny, kontrastowy motyw, odpowiedni do długich sesji programowania.

```bash
x claude stl setup --theme dracula
```

![3](/pl/image/mod/claude.5_3.webp)

## Najczęściej zadawane pytania (FAQ)

### P1: Jakie motywy są obsługiwane?

`x claude stl` ma obecnie ponad 70 starannie wyselekcjonowanych wbudowanych schematów kolorów — od klasycznych Solarized i Monokai po nowoczesne style Dracula i Nord, wystarczających, by zaspokoić wymagania estetyczne większości deweloperów.

Nie musisz zapamiętywać wszystkich nazw motywów. Po wpisaniu `x claude stl setup --theme` naciśnij klawisz TAB, aby wyświetlić i wybrać z listy wszystkich aktualnie obsługiwanych motywów.

### P2: Czy po zmianie motywu muszę restartować Claude Code?

Nie. x-cmd dąży do zapewnienia bezproblemowej konfiguracji. Zwykle po uruchomieniu polecenia i udanym przełączeniu motywu konfiguracja wchodzi w życie natychmiast. Nie musisz przerywać bieżącej pracy ani restartować Claude Code — nowy styl paska stanu pojawi się od razu na dole terminala.

### P3: Czy mogę w pełni dostosować kolory lub układ?

Funkcje dostosowywania przez użytkownika nie są obecnie dostępne.

Obecny mechanizm opiera się na szybkim przełączaniu między gotowymi bibliotekami wysokiej jakości motywów. Jeśli istniejąca biblioteka motywów nie spełnia Twoich potrzeb albo chcesz zobaczyć w niej konkretny schemat kolorów, śmiało [zgłoś Issue w repozytorium projektu](https://github.com/x-cmd/x-cmd) — rozważymy dodanie obsługi w przyszłych aktualizacjach.
