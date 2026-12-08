---
url: /pl/start/cs-student.md
---

# Przewodnik szybkiego startu dla pasjonatów informatyki

## Dlaczego używać wiersza poleceń

::::ul
:::li Integracja różnorodnych możliwości
Gdy przez długi czas robisz tylko jedną rzecz, wystarczy, że znasz graficzny interfejs danej aplikacji; ale gdy zajmujesz się wieloma:

Na przykład podczas programowania, na potrzeby testów, musisz ustawić wskazanie domeny w Alibaba Cloud DNS na testowy serwer Tencent Cloud. Możesz otworzyć osobno dwie strony internetowe, zalogować się, znaleźć odpowiednie strony i ustawić.

Ale jeśli znasz wiersz poleceń, jednym poleceniem sprawdzisz adres IP testowego serwera, drugim ustawisz rozwiązywanie domeny, a trzecim sprawdzisz, czy rozwiązywanie działa
:::

:::li Polecenia jako kod
Raz poprawnie napisane można w zasadzie przenieść do różnych środowisk:

- Można połączyć serię poleceń w skrypty
- Wykorzystując analogię z Rękawicą Nieskończoności Thanaosa: każde polecenie to klejnot, a Rękawica Nieskończoności to x-cmd. Różnica polega na tym, że x-cmd pomoże Ci też automatycznie pozyskiwać klejnoty za pomocą wbudowanego menedżera pakietów
:::
::::

## Dlaczego używać x-cmd

x-cmd to kryształ doświadczeń zebranych w latach obserwacji pracy, z celami:

::::ul
:::li Szybka reakcja w różnych środowiskach
Na różnych etapach inżynierowie muszą szybko reagować na wymagania programistyczne, wdrożeniowe, diagnostyczne i operacyjne w diametralnie różnych środowiskach:

- **Różne systemy**: środowisko deweloperskie macOS, serwery Ubuntu, obrazy kontenerów alpine, środowiska prezentacji na miejscu w Windows
- **Różne shelle**: środowisko deweloperskie zsh, serwery bash, wiele kontenerów (typu alpine) obsługuje wyłącznie ash
- **Środowiska kontenerowe**: systemy kontenerowe są zwykle bardziej odchudzone. Choć najlepiej przegląda się logi i narzędzia monitorujące kontenery, logi nigdy nie wystarczą, gdy pojawią się problemy — czasem trzeba zalogować się do kontenera, by zdebugować problem
- **Brak sieci zewnętrznej**: serwery są w sieciach wewnętrznych
- **Różne sieci regionalne**: serwery w Alibaba Cloud China, środowisko deweloperskie w międzynarodowym AWS
- **Środowisko bez uprawnień**: na serwerach klientów każda zmiana na poziomie systemu wymaga namysłu; na przykład `apt install` wyzwalający aktualizacje zależności, które powodują awarie, miałby nieakceptowalne skutki
:::

:::li Szybkie wdrażanie skryptów
Niektóre skrypty trzeba szybko wdrożyć w różnych środowiskach:

- Te skrypty są typu „kurza kość" (jīlèi — dosłownie kurza kość: bez smaku, ale szkoda by je wyrzucać). Przechodzenie przez proces wydania jest przesadą, koszty zarządzania są wysokie, a potrzebny jest sposób na szybkie użycie ich na różnych komputerach
- Choć wydają się nieistotne, w krytycznych momentach mogą trafić w cel i zabić jednym ciosem, jak „Flicking Finger Divine Skill" Huang Yaoshi (tánzhǐ shéntōng)
- Jednocześnie nie da się ich upublicznić
:::
::::

## Zaczynajmy

Dla najlepszych wrażeń zalecamy Linux/Mac; jeśli używasz Windows, zalecamy WSL. git-bash wiąże się z pewną utratą wydajności.

```bash
# Instalacja
eval "$(curl https://get.x-cmd.com)"
```

Z uwagi na to, że wszyscy jesteście nowi w wierszu poleceń, samouczki będą skierowane na interakcję z użytkownikiem, z pełnym wykorzystaniem AI do eksploracji.

## Podstawowe użycie

### Na początek: zagrajmy

Zanim zaczniemy, zagrajmy w Tetris:

```bash
x shtris
```

## Wróćmy do tematu — zarządzanie pakietami w x-cmd

x-cmd używa wewnętrznie shella i awka, aby realizować wiele funkcji, ale wiele funkcji wymaga zewnętrznych pakietów open source. Dlatego x-cmd jest wyposażony w menedżera pakietów zawierającego 536 potężnych, nowoczesnych narzędzi wiersza poleceń. W przeciwieństwie do shtris, które opiera się na shellu, większość pakietów to narzędzia binarne.

Na przykład narzędzia wiersza poleceń do sprawdzenia bieżącego dysku:

```bash
x yazi  # Menedżer plików
x duf   # Sprawdzenie bieżącego dysku, nowoczesny zamiennik du
x dust  # Alternatywa dla systemowego du przy podglądzie plików
x smart # Sprawdzenie danych sprzętowych dysku
```

Więcej odniesień w [pkg](/pl/pkg/.md)

## Główny cel menedżera pakietów x-cmd — szybka instalacja i zarządzanie silnikami skryptowymi

x-cmd potrafi instalować, przełączać i zarządzać środowiskami uruchomieniowymi różnych języków programowania:

```bash
x env use node=v20.11.1
node -v

x env use node=v19.9.0
node -v
```

Tego narzędzia nie wymyślił x-cmd; przy programowaniu w Javie do zarządzania używano sdkman, a przy programowaniu w node/typescript — nvm.

Na tej podstawie x-cmd potrafi szybko wykonywać kod:

```bash
x python -c 'print("hello x-cmd")'

x node -e 'console.log("hello x-cmd")'
```

Na codzień realizowanie funkcji w posix shellu i awku nie jest wygodne; lepszym wyborem są typowe silniki skryptowe, takie jak python/js/lua.

:::details Dlaczego x-cmd używa implementacji sh/awk {open}
1. Minimalny czas uruchamiania — to był powód porzucenia implementacji w node
2. Shell i awk istnieją we wszystkich środowiskach posix
3. Implementacje binarne są nieprzejrzyste podczas wdrażania; same skrypty sh/awk mogą stać się dla doświadczonych użytkowników na maszynach docelowych szybkim materiałem referencyjnym

x-cmd miał wczesne próby z typescript/golang/rust/bash; z powodów powyższych pokonał wiele trudności na sh/awk. Filozofia i projekt posix shella i awka definiują postać x-cmd.
:::

## LLM

W trakcie wdrażania x-cmd nagle istotne okazało się LLM — LLM stało się najpotężniejszym klejnotem w Rękawicy Nieskończoności x-cmd.

Publiczne CLI dla LLM i lokalne moduły aplikacji LLM udostępniono wcześnie, ale nie od razu je wydano, bo zastanawialiśmy się nad ich integracją i szukaliśmy najbardziej odpowiedniego wzorca użycia w scenariuszach wiersza poleceń.

Obecnie zalecamy zacząć od gemini pro, ponieważ darmowa wersja ma mniej ograniczeń. Zobacz [gemini](/pl/mod/gemini.md)

Musisz uzyskać klucz dostępu do gemini.

Skonfiguruj gemini:

```bash
x gemini --cfg init
```

Spróbuj czatu:

```bash
# Spróbuj czatu
@gemini jak sprawdzić czas w wierszu poleceń

# Spróbuj co
, kim jestem aktualnie
```
