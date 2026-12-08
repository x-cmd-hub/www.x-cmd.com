---
url: /pl/mod/free/cookbook-1.md
---

# Mac działa wolno, pamięć pełna? Ukryta prawda o pamięci w macOS — x free odsłania wszystko

Zastanawiasz się, czy Twój Mac ma wystarczająco dużo pamięci? vm_stat jest zbyt surowy, a Menedżer zadań zbyt podstawowy.

Spróbuj x free — polecenia free od x-cmd, zaprojektowanego specjalnie dla macOS — i zrozum złożone stany pamięci na pierwszy rzut oka.

## Szybki start

```bash
x free
```

![x free](/pl/image/mod/free.1_1.webp)

x free dzieli informacje o pamięci na trzy warstwy, z których każda służy innym potrzebom:

- **Warstwa Mem i Swap**: sprawdź pamięć całkowitą i szybko oceń, czy jej wystarcza. Jeśli nie chcesz zagłębiać się w terminologię, skup się po prostu na wartości reusable.
- **Warstwa Detail**: zobacz, dokąd trafia pamięć, i zrozum zużycie pamięci według przeznaczenia. To kluczowa warstwa przy analizie pamięci i optymalizacji wydajności.
- **Warstwa vm_stat**: zobacz surowe dane z niskopoziomowych prymitywów systemu. Jeśli nie jesteś inżynierem systemowym ani pasjonatem, w codziennej pracy możesz ją pominąć.


## Filozofia projektu

Główne cele projektowe modułu `x free`:

- **Zapewnić użyteczne abstrakcje użytkownikom macOS**: przeorganizować surowe dane `vm_stat` w logicznie przejrzysty widok dwuwarstwowy Detail/vm_stat, dzięki czemu złożony model pamięci macOS staje się zrozumiały
- **Zoptymalizować wyświetlanie dla użytkowników Linuksa**: uprościć wyjście klasycznego polecenia `free`, zastępując mylące `buff/cache` koncepcją `reusable`, która od razu wszystko wyjaśnia

### Kluczowa innowacja: model przybliżenia oparty na tożsamościach

**To nie jest oficjalny model macOS — to oryginalny framework rozumienia pamięci opracowany przez zespół x-cmd.**

Mierząc się ze złożonymi statystykami pamięci macOS (kilkadziesiąt liczników, takich jak `wired`, `active`, `inactive`, `speculative`, `purgeable`), wyprowadziliśmy **prostą tożsamość**:

```
app + purgeable + cache ≈ active + inactive + spec
```

To równanie jest sednem `x free`:
- **Lewa strona (warstwa Detail)**: rozumiej pamięć z perspektywy użycia — aplikacje, cache możliwe do wyzwolenia, cache plików
- **Prawa strona (warstwa vm_stat)**: rozumiej pamięć z perspektywy stanu — aktywna, nieaktywna, spekulatywna

Dzięki tej tożsamości **uprościliśmy złożone statystyki pamięci macOS do 6 pojęć**, zachowując jednocześnie **kluczowe informacje**: która pamięć to dane użytkownika (app), która jest możliwa do wyzwolenia (purgeable/cache), a która jest zarezerwowana przez system (wired).

**Wartość tego projektu**:
- o połowę mniej pól niż w `vm_stat`, ale zachowuje 90% wglądu
- jedna warstwa abstrakcji więcej niż w Menedżerze zadań, co pomaga użytkownikom zrozumieć, „dokąd zniknęła moja pamięć”
- kodowanie kolorami i podkreśleniami sprawia, że odzyskiwalność pamięci jest widoczna na pierwszy rzut oka

## Zaawansowane użycie

### Monitorowanie w czasie rzeczywistym (obserwuj zmiany pamięci)

Aby obserwować trendy zużycia pamięci, dodaj flagę `-s` zapewniającą ciągłe odświeżanie:

```bash
x free -s 2   # Odświeżanie co 2 sekundy
```

Naciśnij `Ctrl + C`, aby zakończyć monitorowanie.

### Format CSV (do przetwarzania wsadowego)

Jeśli chcesz zaimportować dane do arkusza kalkulacyjnego albo skryptu:

```bash
x free --csv   # Wyjście w formacie CSV
```

## Najczęściej zadawane pytania

### Q: Jak szybko rozpoznać, który rodzaj programu pożera pamięć?

Uruchom x free i skup się na różnicy między used i app:
- Jeśli app jest bliskie used, to sam program zużywa pamięć (zamknij go, jeśli trzeba)
- Jeśli app jest znacznie mniejsze niż used, to zużycie cache (zwykle normalne)
- Jeśli wired pozostaje wysokie, jądro systemu zużywa zbyt wiele (rozważ restart)

### Q: Czy to normalne, że reusable jest niski, a komputer nie działa wolno?

Tak. Niskie reusable nie oznacza natychmiastowego spowolnienia — oznacza tylko mniej „pamięci zapasowej”. macOS aktywnie kompresuje pamięć (compressed), więc nawet jeśli reusable zbliża się do 0, dopóki compressed nie rośnie w sposób ciągły, system działa dobrze. Na co naprawdę powinieneś zwracać uwagę, to reusable pozostające niskie I compressed rosnące w sposób ciągły.

### Q: Który widok powinienem sprawdzać — Detail czy vm_stat?

Detail (warstwa logiczna) sprawdzaj na co dzień — bezpośrednio mówi, kto zużywa pamięć, a co jest możliwe do wyzwolenia. vm_stat (warstwa fizyczna) sprawdzaj przy debugowaniu — odpowiada oficjalnym danym Apple i jest przydatny w diagnozowaniu anomalii.

Ten projekt dwuwarstwowy sprawia, że złożony model pamięci macOS staje się jasny i łatwy do zrozumienia.

### Q: Czym to się różni od Menedżera zadań?

`x free` wyświetla bardziej profesjonalne dane o klasyfikacji pamięci:
- **wired**: pamięć siłą zarezerwowana przez jądro systemu, nie można jej zwolnić
- **active**: pamięć aktywnie używana przez programy
- **inactive**: pamięć chwilowo nieużywana przez programy (może być wyzwolona w każdej chwili)
- **compressed**: pamięć zużyta po kompresji
- **cache**: cache plików, można go zwolnić w każdej chwili
