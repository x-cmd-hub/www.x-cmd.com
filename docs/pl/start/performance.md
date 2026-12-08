---
url: /pl/start/performance.md
---

# Wydajność

Cele wydajności X-CMD mają balansować możliwości i efektywność:

::::ul
:::li Zgodność z systemami wbudowanymi
Zapewnia płynne działanie na wbudowanych systemach Linux o ograniczonych zasobach (takich jak Raspberry Pi 3/4), dbając o dobre wrażenia użytkownika. To jest cel główny.
:::

:::li Szybkie ładowanie
Cele szybkiego uruchamiania:
- Pełny czas ładowania w środowiskach interaktywnych nie przekracza 150ms
- W środowiskach skryptowych nie przekracza 30ms
- Najlepiej 45ms i odpowiednio 15ms na MacBooku M3
:::
::::

Obecnie testy na systemach wbudowanych prowadzimy głównie na Raspberry Pi 3/4, czyli na sprzęcie o stosunkowo ograniczonych zasobach. Po ustabilizowaniu produktu wydajność będzie stale optymalizowana. Celem X-CMD jest stabilne działanie na różnych wbudowanych urządzeniach z Linux i zapewnienie dobrego doświadczenia w CLI.

## Perspektywa wydajności: kilka naturalnych wygranych architektury

W [FAQ zasad projektowych](/pl/start/design-faq#pure-shell-and-awk-wont-performance-be-poor-and-wont-it-waste-power.md) udzieliliśmy krótkiej odpowiedzi. Tutaj rozwijamy te punkty w pełne rozważania — to rozumowanie architektoniczne, a nie dane z benchmarków.

### Dominuje operacja sieciowa I/O; praca na tekstach w shellu nie jest wąskim gardłem

Większość tego, co x-cmd skleja, jest ograniczona przez I/O, często przez I/O sieciowe. W takich zadaniach dominującym kosztem jest oczekiwanie na sieć (zwykle 200ms–2s); przetwarzanie tekstów w shellu w tym samym torcie pozostaje poniżej 10ms — do zignorowania wobec oczekiwania na sieć.

### Narzut uruchamiania omija czysty shell

Nawet w dziedzinach, w których błyszczy C i jego krewni, shell niekoniecznie jest wolniejszy. Każde zadanie uruchomione jako proces shella płaci koszt fork/exec (zwykle 3–10ms). Ale trywialne zadanie napisane w czystym shellu kończy się w mniej niż 1ms obliczeń. To nie shell bije C — to brak kosztu uruchamiania przy każdym wywołaniu.

Konkretny przykład: moduł `x date`. Napisaliśmy go w czystym shellu — nie po to, by wymyślać koło od nowa, ale dlatego, że w długo działających skryptach logujących nie chcemy, by każda linia płaciła 3ms za wywołanie zewnętrznego `date`. `x date` zwraca dokładność do milisekundy w około 0.1ms od początku do końca, co jest szczególnie oszczędne przy wielokrotnym wywoływaniu w wieloetapowych skryptach potokowych.

### Pamięć: procesy krótkotrwałe a procesy długotrwałe

x-cmd wczytuje moduły przez `source` tylko na żądanie, więc jego zużycie pamięci pozostaje niskie. Co ważniejsze, gdy proces shella kończy zadanie i się kończy, dynamicznie wczytane biblioteki i zajmowana przez nie pamięć są zwalniane.

To fundamentalnie inny paradygmat niż długo działające aplikacje JS / Python / Go / Rust — takie procesy często pracują godzinami, a nawet dniami, a pamięć powoli rośnie.

Porównaj [OpenClaw](https://github.com/openclaw/openclaw) z `x claw`: `x claw` realizuje zadanie, komponując krótkotrwałe procesy i polegając na tych samych stabilnych mechanizmach, które OS dopracowywał przez pół wieku — izolacji procesów, ładowaniu na żądanie i zwalnianiu pamięci przy zakończeniu procesu. Wzrost pamięci i jej narastanie w długo działających procesach takich jak OpenClaw — oraz wynikające z tego kaskadowe problemy z kompresją pamięci i presją na swap — są w ścieżce `x claw` z założenia pominięte.

### Ścieżki obciążone CPU: x pkg przejmuje resztę

Dla obciążeń CPU x-cmd opiera się na naszym własnym, starannie wyselekcjonowanym systemie [x pkg](/pl/start/pkg-management.md) — bez potrzeby uprawnień root, na żądanie, z każdym binarium sprawdzonym przez nas. To daje x-cmd wyraźną granicę między „zostań w paradygmacie shella” a „idź po pełną wydajność natywną”.

### Pobór mocy spada proporcjonalnie

Zsumowawszy powyższe: szybsze uruchamianie, brak zbędnych forków procesów, wybór najszybszej ścieżki w każdym scenariuszu i dokładniejsze zwalnianie pamięci — łączny pobór mocy spada proporcjonalnie.

> Powyższe to rozumowanie architektoniczne, a nie rygorystyczne dane z benchmarków. Konkretne liczby opublikujemy osobno, gdy je zbierzemy.

## Problemy z wydajnością Git Basha i strategie łagodzenia

Implementacja podpowłoki w Git Bashu ma problemy z wydajnością, szczególnie wpływające na renderowanie motywów w [module theme](/pl/mod/theme.md). Podjęto kroki zaradcze, aby zapewnić komfort użytkownika.

::::ul
:::li Zaktualizuj Git Basha
Używanie nowszych wersji Git Basha (Bash 5 i nowsze) skutecznie poprawia wydajność, bo nowe funkcje ograniczają zależność od zewnętrznych poleceń.
:::
::::

[Moduł theme](/pl/mod/theme.md) daje funkcje motywów w stylu oh-my-zsh, ale renderowanie motywów i wyświetlanie interfejsu terminala w Git Bashu mogą na słabym sprzęcie nadal dawać lekkie opóźnienia.

Choć WSL2 zapewnia lepsze środowisko uruchomieniowe i integrację zasobów z Windows, bezpośrednie rozwiązania dla systemów natywnych pozostają kluczowe. Będziemy je stale ulepszać, aby użytkownicy Git Basha mieli płynniejsze doświadczenie.
