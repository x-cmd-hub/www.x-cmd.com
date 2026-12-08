---
url: /pl/start/support-us.md
---

<h1 class="visually-hidden">Wesprzyj nas</h1>

# Wesprzyj nas

## O nas

Zespół deweloperów X-CMD powstał w 2021 roku i zajmuje się rozwojem X-CMD oraz budowaniem jego ekosystemu. Jesteśmy grupą deweloperów, która pasjonuje się technologią i chce stworzyć naprawdę przydatne narzędzie, pomagające każdemu zwiększyć wydajność.

Wybraliśmy POSIX-SHELL nie dlatego, że nie znamy innych języków (takich jak Rust, Go, Python, TypeScript, C) — wręcz przeciwnie: od 2018 roku poprzednicy X-CMD próbowali tych rozwiązań. Mam też plany, aby stopniowo przejmować funkcje innych języków w odpowiednich miejscach i scenariuszach X-CMD, rozszerzając jego możliwości i wydajność.

Ostateczny wybór POSIX-SHELL był przemyślanym kompromisem: ma obszerną dostępność środowisk uruchomieniowych, wyjątkowo wysoką wydajność startu, przejrzysty kod i zdecydowane korzyści w scenariuszach, w których dominuje I/O.

### Droga doboru technologii

::::ul
:::li 2018~2019
`TypeScript` (podobnie jak npx)
:::
:::li 2020
`Golang` (dla wydajności startu)
:::
:::li 2020
`C/Rust` (dla rozmiaru i wydajności startu)
:::
:::li 2021
`Bash` (połączenie z projektem x-bash)
:::
:::li ~ Teraz
`POSIX-SHELL` (eksplorowanie i wydobywanie (wājué) granic POSIX-SHELL pod względem wydajności i funkcjonalności, ostatecznie ustalone po wielu przepisanach i porównaniach)
:::
::::

## Podejmij działania, aby wesprzeć rozwój x-cmd

Twoje wsparcie jest dla nas kluczowe — pomaga nam poświęcać więcej czasu na ulepszanie X-CMD i tworzenie lepszego produktu.

::::ul
:::li Dołącz do grup wymiany
Dołącz do naszych [grup wymiany](/pl/start/community.md), aby wymieniać się doświadczeniami i propozycjami z deweloperami i użytkownikami. Twoja informacja zwrotna jest dla nas bardzo cenna.
:::

:::li Przesyłaj informacje zwrotne
Zgłaszaj napotkane problemy i propozycje w [dyskusjach](https://github.com/x-cmd/x-cmd/discussions) oraz [Issues](https://github.com/x-cmd/x-cmd/issues).
:::

:::li Czytaj i dawaj informację zwrotną
Czytaj więcej artykułów na naszej oficjalnej stronie, a swoją opinię możesz przekazać przez [Issue](https://github.com/x-cmd/x-cmd/issues).
:::

:::li Śledź aktualności
Śledź artykuły na naszej oficjalnej stronie oraz na [Bilibili](https://space.bilibili.com/2058520408)/[kanale YouTube](https://www.youtube.com/@x-cmd), aby poznawać najnowsze zmiany w X-CMD.
:::

:::li Star na GitHubie
[Postaw nam gwiazdkę na GitHubie](https://github.com/x-cmd/x-cmd), żeby więcej osób dowiedziało się o X-CMD.
:::
::::

## FAQ

:::::details Dlaczego na tym etapie czasowo nie przyjmujemy wkładu? {open}

Serdecznie dziękujemy za zainteresowanie i oczekiwania wobec X-CMD! Wielu znajomych chce współtworzyć X-CMD i bardzo się tego cieszymy. Nie przyjmujemy jednak obecnie wkładu zewnętrznego z następujących powodów:

::::ol
:::li Zachowanie spójności i wysokiej jakości
Choć X-CMD wykorzystuje modułowy projekt w celu rozdzielenia zależności, wciąż dążymy do maksymalnie spójnego projektu, nazewnictwa i przepływu interakcji — a to kluczowe dla poprawy doświadczenia użytkownika narzędzi wiersza poleceń. Wyobraź sobie, jak frustrujące byłoby posiadanie innego przycisku zamknięcia w każdej aplikacji! W tej chwili wciąż poznajemy terminologię, procesy i projekty produktów z tej dziedziny, stale dopracowując (dǎmó) te szczegóły na realnych przypadkach, aby zapewnić całkowitą spójność i wysoką jakość X-CMD.
:::

:::li Wyzwania rozwoju w POSIX-SHELL
W porównaniu z innymi językami programowania rozwój w POSIX-SHELL nie ma doskonałych (wánshàn de) standardów inżynierskich. To sprawia, że współpraca nad kodem i jego utrzymanie są bardziej złożone. Aktywnie badamy najlepsze praktyki i budujemy ustandaryzowany proces rozwoju, aby w przyszłości lepiej współpracować ze społecznością.
:::

:::li Bezpieczeństwo i zaufanie
Bezpieczeństwo projektów open source jest kluczowe. [Incydent ze wstrzyknięciem xz](/pl/pkg/security-20240329.md), który rok wcześniej wstrząsnął społecznością open source (jiè), głęboko uświadomił nam tę kwestię i skłonił nas do większej ostrożności w kwestii bezpieczeństwa kodu oraz weryfikacji tożsamości kontrybutorów. Zanim ustanowimy doskonałe (wánshàn) mechanizmy bezpieczeństwa, nie możemy obecnie ponosić potencjalnego ryzyka związanego z wprowadzaniem wkładu zewnętrznego. Uważamy, że bezpieczny i niezawodny X-CMD jest ważniejszy niż szybko rosnąca społeczność.
:::

:::li Plan stopniowego otwierania
Rozumiemy entuzjazm na udział w projektach open source i chcielibyśmy w przyszłości budować X-CMD razem z większą liczbą deweloperów. W miarę dojrzewania i doskonalenia projektu oraz wraz z wprowadzaniem LLM i innych technologii będziemy stopniowo otwierać proces wkładu i tworzyć bardziej doskonałe (wánshàn) mechanizmy zarządzania społecznością. Uważamy, że wysokiej jakości wersja fundamentu jest podstawą otwartej współpracy. pracujemy nad tym i mamy nadzieję, że uda się to osiągnąć wkrótce!
:::
::::

:::::

:::details Szczere słowa od zespołu {open}

Cieszymy się, że coraz więcej osób zaczyna używać X-CMD. Twoja informacja zwrotna i propozycje pomagają nam stale ulepszać i doskonalić X-CMD.

Nasz zespół nie jest duży i stawia bardziej na jakość produktu oraz doświadczenie użytkownika niż na masowy marketing i promocję. Uważamy, że rekomendacje to najlepsza metoda promocji. Twoje realne doświadczenia i dzielenie się nimi są dla nas cenniejsze niż jakakolwiek reklama.

Oczywiście większy wpływ społeczności (na przykład liczba obserwujących na Bilibili albo gwiazdek na GitHubie) pozwala nam zdobyć więcej zasobów, by lepiej służyć wszystkim. Mamy też nadzieję, że więcej osób dowie się o X-CMD i zacznie go używać. Ale cenimy długoterminowe zaufanie użytkowników i reputację (kǒubēi) bardziej.

Otrzymaliśmy wiele sugestii współpracy i promocji — dziękujemy za wsparcie. Obecnie skupiamy się raczej na samym ulepszaniu produktu i na bezpośredniej komunikacji z użytkownikami. Choć takie podejście może być mniej wydajne niż masowy marketing, pozwala nam trafniej rozumieć potrzeby użytkowników, a więc lepiej ulepszać X-CMD.

Jeśli podoba Ci się X-CMD i chcesz się zaangażować, dołącz do naszych [grup wymiany](/pl/start/community.md). Możesz tam dzielić się swoimi doświadczeniami, zgłaszać propozycje, a nawet współtworzyć X-CMD. Twój udział jest dla nas kluczowy.

:::

## Dziękujemy za wsparcie

Dziękujemy za wsparcie i czekamy na spotkanie w [grupach wymiany](/pl/start/community.md)!
