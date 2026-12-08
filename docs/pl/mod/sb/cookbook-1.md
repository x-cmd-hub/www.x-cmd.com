---
url: /pl/mod/sb/cookbook-1.md
---

# x sb - wieloplatformowy sandbox z minimalnymi uprawnieniami w praktyce

W dzisiejszym rozwoju oprogramowania i pracy operacyjnej bezpieczeństwo i izolacja to dwa nieuniknione tematy. Niezależnie od tego, czy deweloper front-end debuguje skrypty, czy inżynier back-end wykonuje nieznane polecenia na środowisku produkcyjnym, zawsze potrzebujemy sposobu na **ograniczenie granic uprawnień programu**, który zapobiegnie przypadkowemu lub złośliwemu dostępowi do sieci, systemu plików czy urządzeń terminala.

Zwykle deweloperzy sięgają po **kontenery Docker**, aby uzyskać izolację środowiska, ale Docker jest w istocie ciężką technologią wirtualizacji — zbyt niewdęczną do tymczasowego uruchamiania małych skryptów albo jednorazowych poleceń. Z kolei nowoczesne języki, takie jak **Deno**, mają wbudowany model sandboxu z "autoryzacją na żądanie", ale ograniczają się do konkretnych ekosystemów i nie mają uniwersalności.

::: info
x sb jest zaprojektowany właśnie na ten przypadek. To wieloplatformowy executor sandbox z minimalnymi uprawnieniami, działający w macOS i Linux, zapewniający bezpieczną izolację dla dowolnego polecenia lub skryptu. Jego filozofia projektu jest taka: przyznaj programom wyłącznie minimalne uprawnienia niezbędne do wykonania zadania, unikając "nadmiernego dostępu"
:::

## Praktyczne scenariusze i przykłady

Poniżej typowe przykłady użycia `x sb` w połączeniu z rzeczywistymi operacjami i pracą deweloperską.

### 1. Zablokuj złośliwym lub nieznanym skryptom dostępu do sieci

Podczas uruchamiania skryptów firm trzecich na środowiskach produkcyjnych największym problemem jest eksfiltracja danych. Dzięki `x sb` możesz jednym kliknięciem zablokować dostęp do sieci:

```bash
x sb airrun python suspicious.py
```

Nawet jeśli skrypt zawiera polecenia `requests.get()` lub `curl`, zostaną one przechwycone przez sandbox.

### 2. Audytuj zachowanie dostępu do plików w trybie tylko do odczytu

Testując nowe narzędzie, możemy obawiać się, że zapisze coś w plikach systemowych. W takiej sytuacji możesz użyć `editrun`:

```bash
x sb editrun bash install.sh
```

Jeśli skrypt spróbuje wykonać `touch /etc/test.conf` lub `rm -rf /tmp/*`, operacja się nie powiedzie. To szczególnie przydatne w audytach bezpieczeństwa oraz w środowiskach CI/CD.

### 3. Uruchamiaj narzędzia deweloperskie w granicach bezpieczeństwa

Czasem chcemy, aby skrypty mogły czytać pliki projektu, ale nie miały dostępu do całego systemu. Na przykład uruchomienie narzędzi sprawdzających kod w projektach front-end:

```bash
x sb --pwd eslint .
```

W tym momencie ESLint ma dostęp wyłącznie do bieżącego katalogu i nie może odczytać katalogu domowego użytkownika ani innych wrażliwych ścieżek.

### 4. Ogranicz dostęp poleceń do katalogu domowego

Niektóre polecenia mogą niejawnie czytać `~/.ssh` lub `~/.gitconfig`. Sterując parametrami `--home`, możesz precyzyjnie zarządzać uprawnieniami:

```bash
# Zezwól na dostęp do katalogu domowego
x sb --home git status

# Zablokuj dostęp do katalogu domowego
x sb git status
```

To zapobiega przypadkowemu wyciekowi kluczy SSH w sandboxie.

### 5. Alternatywa dla lekkiego użycia Dockera

Do pojedynczych zadań Docker jest zbyt ciężki. `x sb` może zastąpić część lekkich potrzeb. Na przykład tymczasowe uruchomienie polecenia ze zablokowaną siecią i zapisem do systemu plików:

```bash
x sb stdiorun node -e "console.log(process.platform)"
```

::: tip
W porównaniu z `docker run --rm ...` to podejście jest bardziej bezpośrednie i wydajne
:::

## Zasady projektu i implementacja platformowa

`x sb` wykorzystuje mechanizmy bezpieczeństwa dostępne na poszczególnych platformach:

::::ul
:::li macOS
Opiera się na `sandbox-exec`, dynamicznie generując tymczasowe pliki profili. Przy każdym wykonaniu polecenia wczytywany jest zminimalizowany profil reguł, ograniczając dostęp procesu do sieci, systemu plików i TTY
:::

:::li Linux
Używa `pledge`, aby symulować środowisko uruchomieniowe o minimalnych uprawnieniach i kontrolować zakres wywołań systemowych, uzyskując podobny efekt
:::

:::li Awaria międzyplatformowa
W systemach nieobsługiwanych możesz ustawić zmienną środowiskową `___X_CMD_SB_RUN_ANYWAY=1`, aby pominąć mechanizm sandboxu, ale kosztuje to część ochrony i nadaje się jedynie do testów
:::
::::

Ta implementacja sprawia, że `x sb` nie zależy od kontenerów, nie wymaga demona, ma wyjątkowo niski narzut wywołania i jest **prawie tak lekki jak bezpośrednie uruchamianie poleceń**.

## Model uprawnień i sterowanie parametrami

`x sb` czerpie z filozofii uprawnień Deno, sterując granicami możliwości za pomocą jawnych parametrów:

::::ul
:::li `--net`
Zezwól na dostęp do sieci
:::

:::li `--tty`
Zezwól na interaktywny TTY
:::

:::li `--pwd`
Zezwól na dostęp do bieżącego katalogu roboczego
:::

:::li `--home`
Zezwól na dostęp do katalogu domowego użytkownika
:::

:::li `--ws`
Zezwól na dostęp do katalogu roboczego (najbliższa ścieżka zawierająca `.x-cmd`)
:::

:::li `--all`
Zezwól na dostęp do całego systemu plików
:::

:::li `--allrx`
Zezwól wyłącznie na odczyt i wykonanie w systemie plików
:::
::::

Ten projekt pozwala użytkownikom otwierać uprawnienia w sposób **oparty na liście dozwolonych**, dzięki czemu skrypty domyślnie działają w minimalnej izolacji.

## Tryby podpoleceń

Aby lepiej pasować do rzeczywistych scenariuszy, `x sb` udostępnia także trzy predefiniowane tryby:

::::ul
:::li `airrun`
Zezwól na dostęp do lokalnego systemu plików i TTY, ale zablokuj dostęp do sieci
:::

:::li `editrun`
Tryb tylko do odczytu, blokuje wszystkie operacje zapisu i usuwania w systemie plików
:::

:::li `stdiorun`
Najbardziej restrykcyjny tryb, zachowuje wyłącznie standardowe wejście i wyjście, blokuje sieć i modyfikacje systemu plików
:::
::::

Tryby te pozwalają szybko wybrać typowe środowisko izolacji bez ręcznego łączenia parametrów.

## Równowaga między bezpieczeństwem a wydajnością

`x sb` nie jest pomyślany jako zamiennik Dockera, lecz jako **lekki pomocnik bezpieczeństwa**. Jego zalety to:

- **Niski narzut**: brak obrazów, brak demona, minimalne opóźnienie startu
- **Wieloplatformowość**: działa zarówno w macOS, jak i w Linux
- **Minimalne uprawnienia**: domyślnie wszystko zabronione, autoryzacja jawna
- **Elastyczność**: dostępne zarówno szczegółowa parametryzacja, jak i gotowe tryby

W przepływach pracy DevOps sprawdza się szczególnie w:

- Audytowaniu skryptów firm trzecich
- Testowaniu nowych narzędzi
- Zabezpieczaniu środowisk CI/CD
- Zapobieganiu nadmiernemu dostępowi poleceń do danych użytkownika

## Podsumowanie

`x sb` daje deweloperom **prosty, uniwersalny i tani mechanizm uruchamiania w sandboxie**. Odziedziczył filozofię uprawnień Deno, łącząc ją z koncepcją izolacji z Dockera, ale realizuje je w sposób znacznie lżejszy.

W codziennej pracy deweloperskiej i operacyjnej `x sb` może służyć jako warstwa bezpieczeństwa — nawet jeśli skrypt zawiera problemy, ryzyko można ograniczyć w ramach izolacji uprawnień.

Dla zespołów szukających równowagi między **bezpieczeństwem, wydajnością i zgodnością między platformami** `x sb` jest z pewnością narzędziem wartym dodania do zestawu.
