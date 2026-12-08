---
url: /pl/mod/brew.md
---
# x brew

Rozbudowana nakładka na polecenie Homebrew do zarządzania pakietami w macOS i Linuksie.

Zapewnia wygodne polecenia podrzędne do instalowania i wyświetlania pakietów

oraz do zarządzania mirrorami, proxy i analityką.

## Przykłady

Przykład: Wybierz oprogramowanie do instalacji przy użyciu aplikacji TUI

```sh
x brew
```

Przykład: Zainstalować wiele pakietów przy użyciu brew

```sh
x brew install curl wget git
```

Przykład: Wypisz wszystkie zainstalowane pakiety

```sh
x brew ls
```

Przykład: Wypisz wszystkie instalowalne cask Homebrew

```sh
x brew lr --casks
```

Przykład: Skonfiguruj źródło Tsinghua dla Homebrew

```sh
x brew mirror set tuna
```

Przykład: Wyłącz analitykę brew, aby zminimalizować ryzyko dla prywatności

```sh
x brew analytics off
```
## Wprowadzenie



Moduł brew jest poświęcony poprawie wrażeń użytkownika Homebrew w wierszu poleceń. Dostarcza dodatkowych przydatnych funkcji, takich jak zmiana źródeł pobierania Homebrew, konfiguracja proxy i oglądanie danych o pobieraniach.



## Ochrona prywatności przez wyłączenie analityki Homebrew



Domyślnie Homebrew [zbiera dane o użyciu](https://docs.brew.sh/Analytics) (takie jak dane o instalacji, odinstalowaniu i aktualizacji oprogramowania), aby lepiej optymalizować instalowanie i używanie oprogramowania. Zalecamy wyłączenie tej funkcji, aby chronić swoją prywatność.


```bash
x brew a off
```



## Rozszerzone funkcje


1. `x brew mirror` : Zarządza źródłami mirrorów Homebrew i pomaga przełączać się między różnymi mirrorami, takimi jak Alibaba, Tsinghua i USTC.
2. `x brew proxy` : W odróżnieniu od mirrora, proxy służy do ustawienia proxy dla Homebrew. Możesz ustawić proxy globalne albo działające tylko w bieżącej sesji powłoki.
3. `x brew analytics data` :
   - Pobiera dane o pobieraniach oprogramowania z oficjalnych statystyk Homebrew za pośrednictwem strony [Homebrew Formulae](https://formulae.brew.sh/analytics/).
   - Dane można wypisać w formacie JSON lub CSV, używając parametrów `--json|--csv`.
   - Domyślnie otwiera aplikację CSV x-cmd w formacie TUI, przedstawiając dane w tabeli posortowanej malejąco według wolumenu pobrań.
4. `x brew` | `x brew analytics` : Możesz też po prostu użyć `x brew` lub `x brew analytics`, aby interaktywnie wybrać aplikacje do instalacji i zobaczyć dane o pobieraniach.

## Użycie

```sh
x brew
```