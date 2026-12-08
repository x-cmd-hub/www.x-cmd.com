---
url: /pl/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Statystyki pobierania Homebrew i ustawienia prywatności

## Pobieranie oficjalnych statystyk pobierania Homebrew

`x brew` pozwala oglądać dane o pobieraniach i instalacjach podstawowych pakietów Homebrew oraz oprogramowania typu cask.

```sh
x brew analytics data
```

![x brew analytics data](/pl/image/mod/brew.2_1.webp)

Ponadto obsługuje wskazanie formatu wyjścia oraz liczby dni, o które pytamy. Na przykład, aby wypisać 10 najczęściej pobieranych pakietów cask z ostatnich 30 dni w formacie CSV:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Wyłączanie śledzenia analitycznego Homebrew

Domyślnie Homebrew zbiera dane o użyciu, takie jak instalacje, odinstalowania i aktualizacje oprogramowania, aby optymalizować proces instalacji i doświadczenie użytkownika.

Jeśli masz z tym problem, uruchom poniższe polecenie, aby to wyłączyć:

```sh
x brew analytics off
```


---
[Więcej] Aby dowiedzieć się więcej o module brew, odwiedź stronę x-cmd — x-cmd.com/mod/brew

