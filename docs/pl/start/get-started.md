---
url: /pl/start/get-started.md
---

# Szybki start 🚀

Witaj w **X-CMD**!
X-CMD to kompaktowy, a zarazem potężny **zestaw narzędzi wiersza poleceń**:

::::ul
:::li 🧩 Wbudowane moduły
**Ponad 100 modułów funkcjonalnych x-cmd** obejmujących zarządzanie plikami, narzędzia sieciowe, wsparcie rozwoju i wiele więcej
:::
:::li 📦 Menedżer pakietów
Wbudowany menedżer pakietów z **ponad 500 narzędziami**, bez potrzeby uprawnień root
:::
:::li ☁️ Wsparcie AI
Zintegrowane **usługi chmurowe i moduły AI** zapewniające dostęp do dużych modeli językowych jednym kliknięciem
:::
::::

## Trzy kroki na start

:::::ol
::::li Krok 1 · Zainstaluj X-CMD

Wpisz w terminalu następujące polecenie:

```sh
eval "$(curl https://get.x-cmd.com)"
```

Instalacja automatycznie:
- ✅ pobiera i instaluje w `~/.x-cmd.root`
- ✅ tworzy potrzebne katalogi
- ✅ aktualizuje `plik rc` (np. `~/.bashrc`), aby wczytywał polecenie `x`

:::tip Po instalacji
Zacznij używać polecenia `x` bezpośrednio, na przykład:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 Więcej metod instalacji znajdziesz w [Przewodniku instalacji](/pl/start/.md) oraz w [x-install — Szybki start](/pl/install/get-started.md)
::::

::::li Krok 2 · Automatyczne uzupełnianie

X-CMD ma automatyczne uzupełnianie w standardzie:
- Naciśnij <kbd>Tab</kbd>, aby uzupełnić polecenia i opcje
- Automatycznie dostosowuje się do promptów chińskich i angielskich
- Zasoby aktualizują się razem z X-CMD

Zaktualizuj ręcznie zasoby uzupełniania:

```sh
x advise man update
```
::::

::::li Krok 3 · Opanuj wiersz poleceń

**🎨 Upiększ swój terminal** Wypróbuj ponad 130 motywów promptu:

```sh
x theme use dracula
```

**🌐 Testuj sieć** Bardziej intuicyjne wyjście `ping`:

```sh
x ping bing.com
```

**📦 Instaluj narzędzia** Zainstaluj Pythona bez uprawnień root:

```sh
x env use python
```

**🤖 Korzystaj z AI** Wywołaj Gemini / OpenAI / DeepSeek / Grok / Ollama i inne LLM:

```sh
# Interaktywna inicjalizacja
x chat --init

# Wysyłanie zapytań do LLM
@ "Jak skonfigurować trwały MySQL w Dockerze?"
```
::::
:::::

## Aktualizacja i odinstalowanie

::::ul
:::li Zaktualizuj X-CMD
```sh
x upgrade
```
:::
:::li Odinstaluj X-CMD
```sh
x uninstall self
```
:::
::::

## Co dalej

💡 **Odkryj więcej**:

::::ul
:::li [Wyszukiwanie modułów](/pl/mod/.md)
Przeglądaj ponad 100 modułów funkcjonalnych i łącz je jak klocki
:::
:::li [Wyszukiwanie pakietów x-cmd](/pl/pkg/.md)
Odkrywaj ponad 500 zweryfikowanych pod względem bezpieczeństwa narzędzi binarnych
:::
:::li [Wyszukiwanie poleceń instalacyjnych](/pl/install/.md)
Zbiór metod instalacji dla menedżerów pakietów systemu i narzędzi firm trzecich
:::
::::

## FAQ

:::details Konflikt z Carapace {open}

**Konflikt**: Wbudowane w Carapace uzupełnianie polecenia `x` nadpisuje własne uzupełnianie x-cmd.

**Rozwiązanie**: W `~/.zshrc`, `~/.bashrc` lub `elvish.rc` dopilnuj, aby x-cmd był wczytywany po carapace.

Więcej informacji: `x advise addon -h` i `x advise autoload -h`
:::

:::details Konflikt z wtyczką Zinit {open}

**Konflikt**: Zinit zawiera wtyczkę o nazwie `x` do wyodrębniania plików, która koliduje z x-cmd.

**Rozwiązanie**:
1. Wyłącz wtyczkę `x` w Zinit
2. Zmień nazwę wtyczki `x` w Zinit
3. W `~/.zshrc` dopilnuj, aby x-cmd był wczytywany po `zinit`

**Plany na przyszłość**: Rozważamy umożliwienie użytkownikom dostosowywania aliasów x-cmd, ale wymaga to sporo pracy i zajmie trochę czasu.
:::

:::details Konflikt z poleceniem `X` z X.org/Xquartz {open}

**Konflikt**: Na macOS i innych systemach plików niewrażliwych na wielkość liter polecenie `X` z `X.org/Xquartz` może zostać wywołane przez małą literę `x`, co potencjalnie koliduje z x-cmd.

**Ocena skutków**: Zwykle minimalne. Plik wykonywalny x-cmd nazywa się `x-cmd`; bez wczytanego środowiska x-cmd wywołanie `X` wskazuje na `X.org`. Dopiero wtedy, gdy skrypty jawnie używają małej litery `x`, a środowisko x-cmd jest wczytane, może nieoczekiwanie zostać wywołany x-cmd.

**Rozwiązanie**: Używaj w skryptach jednoznaczniejszego polecenia `Xquartz`. (`X` to w rzeczywistości dowiązanie symboliczne do `Xquartz`.)
:::
