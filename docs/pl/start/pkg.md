---
url: /pl/start/pkg.md
---

# Moduł pkg i jego ekosystem

Początkowy cel był prosty: szybko korzystać z typowych małych narzędzi w minimalistycznych środowiskach systemowych, bez uprawnień administracyjnych.

W miarę narastania wymagań rosła funkcjonalność:

::::ul
:::li Zarządzanie wieloma wersjami
Obsługuje przełączanie między wieloma wersjami narzędzi, porównywalne z asdf
:::

:::li Zależności wtyczkowe
Obsługuje zależności w formie wtyczek SQLite
:::

:::li Zależności dynamiczne
Obsługuje zależności dynamiczne jako alternatywę dla kompilacji statycznej
:::

:::li Narzędzia ekosystemów językowych
Obsługuje narzędzia z pip/npm
:::
::::

Obecnie zindeksowanych jest ponad 500 narzędzi. Zespół stoi pod znaczną presją utrzymania.

## Zasady rdzeniowe

::::ol
:::li Bezpieczeństwo i zaufanie
- Binaria oficjalnych projektów mają najwyższy priorytet
- Kompilacja własna jako opcja drugorzędna
- Zachowujemy ostrożność wobec niesystematycznych źródeł trzecich
:::

:::li Brak duplikowania istniejącej pracy
- Oprogramowanie systemowe dostarczane przez systemowych menedżerów pakietów
- Aplikacje o złożonej konfiguracji korzystają z obrazów kontenerów
- Zintegrowany moduł asdf uzupełnia brakujące pakiety
- Moduł [install](/pl/mod/install.md) porządkuje wszystkie metody instalacji
:::

:::li Rezygnacja
- Porzucamy projekty z zaniechaną utrzymanią lub mające doskonałe alternatywy
- Zmniejszamy obciążenie poznawcze użytkowników
- Błędnie dodane wpisy są usuwane bez wpływu na użycie
:::
::::

## Deklaracja pozycjonowania

Traktuj pkg jako **pobieracz typowych narzędzi i środowisk deweloperskich**, a nie menedżer pakietów.

| Scenariusz | Zalecane rozwiązanie |
|----------|---------------------|
| Poważne środowiska produkcyjne | Natywny systemowy menedżer pakietów |
| Aplikacje o złożonej konfiguracji | Podejście kontenerowe |
| Szybkie wypróbowanie narzędzia | `x <software-name>` |
| Zarządzanie środowiskiem deweloperskim | `x env` |

W miarę potrzeb będą dodawane kolejne narzędzia. Priorytet: bezpieczeństwo > stabilność > dostępność
