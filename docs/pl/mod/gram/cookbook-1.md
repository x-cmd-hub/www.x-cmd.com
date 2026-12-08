---
url: /pl/mod/gram/cookbook-1.md
---

# `x gram` — zainstaluj „hamulec awaryjny” dla AI, budując ostatnią barierę bezpieczeństwa dla deweloperów

Wraz ze wzrostem przenikania agentów AI do środowisk deweloperskich stajemy przed wyzwaniami bezpieczeństwa, jakich nie znaliśmy wcześniej.

::: danger
Wyobraź sobie ten koszmar:
- procesy działające bez przerwy całą dobę
- zdolne do samoreplikacji i budzenia się
- z nieograniczonymi uprawnieniami do sieci
- z uprawnieniami do wywoływania narzędzi systemowych
:::

Mimo że mamy nadzieję, że wydarzenia w rodzaju „moltbook” pozostaną tylko buzzwordem, modele open source z usuniętymi ograniczeniami bezpieczeństwa (na przykład seria dolphin) już istnieją. **Korzystając z wygody, którą daje AI, musimy przygotować się na najgorszy scenariusz.**

`x gram` to właśnie narzędzie „ostatniej resortu” — gdy agenci zaczynają zachowywać się nieprawidłowo, wymagają kontroli albo wykazują oznaki samoreplikacji, potrafi siłowo zakończyć powiązane procesy i bezpiecznie obsłużyć wrażliwe dane.

## Poziom 0: codzienna kontrola i szybkie czyszczenie

Przeznaczone na reset środowiska po zakończeniu pracy, zapobiegające pozostawianiu tła w tle.

```bash
# Zakończ wszystkie znane procesy agentów
x gram stop 0
```

> **Zakres:** jednoklikowe ubicie popularnych agentów, takich jak OpenClaw, Claude, Cursor, Windsurf, Devin, oraz ich pochodnych procesów wykonujących żądania sieciowe.

## Poziom 1: czyszczenie głębokie (wraz ze środowiskami uruchomieniowymi)

Gdy agenci zaczynają „działać po swojemu" za pomocą języków skryptowych, musisz ubić nie tylko samego Agenta, ale też narzędzia, które wywołuje.

```bash
# Zakończ jednocześnie środowiska Python, Node.js, Deno i inne
x gram stop 1
```

> **Zakres:** pełne zakończenie powiązanych procesów interpretera, aby po resztkowe skrypty nie działały dalej w tle.

## Poziom 2: izolacja sieciowa (odcięcie wtyczki)

Zapobiega złośliwym agentom „wzywaniu pomocy" przez sieć albo wysyłaniu Twojej lokalnej prywatności.

```bash
# Odcięcie wszystkich procesów łączących się z portami 80/443
x gram stop 2
```

> **Zakres:** fizyczne rozłączenie połączeń HTTP/HTTPS, czyli pełna izolacja na poziomie sieci.

## Poziom 8+: „schron” na dane pamięci

Przy czyszczeniu na wyższym poziomie (8+) `x gram stop` odmawia brutalnego usuwania. Stosujemy strategię **„najpierw izoluj, potem usuń”**:

::::ol
:::li Automatyczne rozpoznanie
Znajdź pliki pamięci agentów (na przykład `soul.md`, `memory.md`)
:::

:::li Bezpieczne archiwizowanie
Zapakuj i przenieś do strefy izolacji `~/.x-cmd.gram/`
:::

:::li Dokładne czyszczenie
Zmiażdż wrażliwe dane w pierwotnej lokalizacji
:::

:::li Zabezpieczenie uprawnieniami
Ogranicz uprawnienia dostępu do zarchiwizowanych plików
:::
::::

```bash
# Wyczyść wszystkie pamięci agentów w katalogu użytkownika
x gram stop 8

# Dokładne czyszczenie na poziomie systemu (operacja wysokiego ryzyka, używaj z ostrożnością)
x gram stop 9
```

## Najczęściej zadawane pytania

### Q1: Dlaczego potrzebuję tego narzędzia?

::: tip
Jak przygotowanie gaśnicy na pożar. Choć na wielką skalę nie doszło jeszcze do utraty kontroli nad AI (shīkòng / AI poza kontrolą), tempo postępu technologicznego wymaga, byśmy byli gotowi na zły dzień. `x gram stop` to narzędzie reagowania na sytuacje kryzysowe, zaprojektowane specjalnie na potrzeby bezpieczeństwa AI.
:::

### Q2: Czy to zaszkodzi mojej normalnej pracy?

::: warning
To narzędzie jest pozycjonowane jako „ostatnia linia obrony”. W normalnym przepływie pracy powinieneś polegać na zarządzaniu uprawnieniami; sięgaj po to narzędzie tylko wtedy, gdy podejrzewasz anomalie agentów albo potrzebujesz całkowicie zresetować środowisko.
:::

### Q3: Jak odzyskać zisolowane dane?

Dane są bezpieczne, tylko zamknięte.

```bash
# Zobacz strefę izolacji
ls ~/.x-cmd.gram/

# Przywróć uprawnienia dostępu (wykonaj po potwierdzeniu bezpieczeństwa pliku)
chmod +r ~/.x-cmd.gram/[archive_file].tar
```

## Podsumowanie

> **Nie jesteśmy przeciw rozwojowi AI. Sam X-CMD angażuje się w promowanie AI w wierszu poleceń.**

Ale czerpiąc korzyści z technologii, zachowanie niezbędnej czujności i zatrzymanie „hamulca awaryjnego” to wyraz odpowiedzialności każdego dewelopera za siebie i za swoje systemy.

::: info
W tej epoce gwałtownego rozwoju AI (kuángbēn / AI pędzący na luzie) niechajmy razem patrzymy w gwiazdy i mocno trzymamy lejce w dłoniach.
:::
