---
url: /pl/mod/termux/cookbook-1.md
---

# Termux - zbuduj przenośne środowisko terminalowe

Termux to aplikacja terminalowa działająca w systemach Android, z obsługą środowiska podobnego do Linuksa. Dzięki niej użytkownicy mogą korzystać na urządzeniach mobilnych ze standardowego shella, menedżerów pakietów, języków programowania (takich jak Python, Node.js), narzędzi kontroli wersji (takich jak Git) i narzędzi zdalnego połączenia (takich jak SSH).

Dla deweloperów, którzy muszą wykonywać zadania w dowolnym momencie, administratorów systemów i użytkowników skryptów automatyzujących Termux oferuje lekką, elastyczną platformę mobilną, która nie wymaga uprawnień root.

---

## Użyj `x termux`, aby zoptymalizować działanie Termux

`x termux` to rozbudowany zestaw poleceń zaprojektowany przez [x-cmd](https://x-cmd.com) specjalnie dla środowiska Termux. Ma na celu upraszczać procesy obsługi, zwiększać wydajność konfiguracji i zapewniać nowym użytkownikom bardziej przyjazne i przystępne doświadczenie w terminalu.

::: tip
Ponadto x-cmd udostępnia bardziej zwięzły sposób uruchamiania poleceń w środowisku Termux za pomocą `m`, gdzie `m` domyślnie mapowane jest na `x termux`. Ten alias poleceń pochodzi od słowa "machine" i podkreśla, że korzystasz z programowalnej, zdalnie sterowanej maszyny terminalowej
:::

---

## Przegląd typowych rozszerzeń x termux

### Rozszerzenie zarządzania pakietami: uproszczony proces instalacji

Wbudowane polecenie `pkg` Termuxa pomaga szybko znajdować i instalować oprogramowanie. x-cmd dostarcza na tym poziomie opakowanie wyższego poziomu:

::::ul
:::li Automatyczna instalacja zależności
Gdy uruchomisz polecenie, które nie jest zainstalowane, x-cmd automatycznie wywoła `pkg install`, aby je zainstalować — bez ręcznego szukania nazw pakietów
:::

:::li Strategia izolacji środowiska
Na systemach stacjonarnych narzędzia są instalowane w katalogu użytkownika, bez zaśmiecania środowiska systemowego
:::

:::li Interaktywny interfejs wyboru pakietów
Za pomocą polecenia `m pkg` możesz przeszukiwać i wybierać pakiety przez fzf, co poprawia komfort pracy
:::

:::li Spójne zachowanie między platformami
Niezależnie od tego, czy to Android, Linux, czy macOS, x-cmd zachowuje spójną logikę wywołań, dzięki czemu możesz cieszyć się jednolitym doświadczeniem na różnych platformach
:::
::::

- Uruchamianie środowisk językowych za pomocą x-cmd
```bash
x python  # Automatycznie zainstaluj i uruchom Pythona
x node
```

- Wizualne zarządzanie pakietami przez fzf: za pomocą polecenia `m pkg` możesz otworzyć w terminalu interfejs interaktywny, w którym przejrzysz, przeszukasz, wybierzesz i zainstalujesz pakiety Termux, bez ręcznego wpisywania poleceń i zapamiętywania złożonych nazw pakietów.
```bash
m pkg
```
![pkg_image](/pl/image/mod/termux_pkg_image.webp)

---

### Szybka zmiana mirrorów oprogramowania

Ze względu na różnice w środowiskach sieciowych oficjalne źródło oprogramowania Termux może być wolno dostępne w niektórych regionach. W takiej sytuacji możesz użyć polecenia `termux-change-repo`, aby przejść na mirrory krajowe, takie jak TUNA, USTC czy Alibaba Cloud. Użytkownicy x-cmd mogą bezpośrednio użyć `m cr`, aby szybko wybrać i zastosować źródło mirrorów.
```bash
m cr
```

::: tip
To polecenie udostępnia interfejs interaktywny do wyboru mirrora i automatycznie tworzy kopię zapasową, aktualizuje oraz odświeża konfigurację źródeł, bez ręcznej edycji plików
:::

![cr](/pl/image/mod/termux_cr.webp)

### Podgląd informacji o systemie (wrapper na bazie `getprop`)

Polecenie `getprop` w Androidzie pozwala oglądać informacje o systemie. Ze względu na dużą ilość danych prowadzi jednak do niepełnego wyświetlania informacji na telefonach, co utrudnia ich przeglądanie.

Polecenie `pp` dostarczone przez x-cmd upiększa je i opakowuje, łącząc je z fzf, aby zapewnić interaktywne filtrowanie. Dzięki temu deweloperzy, użytkownicy terminala i skrypty automatyzujące mogą szybko odpytywać o kluczowe właściwości systemu.

1. Użyj fzf do interaktywnego podglądu właściwości systemu
```bash
m pp
```
![m_pp](/pl/image/mod/termux_pp.webp)

2. Zaawansowane przykłady użycia
- Filtruj właściwości wyrażeniem regularnym (zaczynające się od `sms`)
```bash
m pp ^sms
```
- Wyjście w formacie JSON + filtr wyrażeniem regularnym
```bash
m pp -j ^gsm
```
- Zapytaj o wartość konkretnej właściwości (na przykład operatora SIM)
```bash
m pp get gsm.sim.operator.alpha
```

## Podsumowanie: uzupełnienia narzędzi, które czynią Termux wydajniejszym i przyjazniejszym

Dzięki `x termux` użytkownicy Termuxa zyskują na bazie natywnych funkcji bardziej przyjazne i wydajne doświadczenie w terminalu. Niezależnie od tego, czy chodzi o uproszczenie instalowania zależności, czy o interaktywny podgląd informacji o systemie, te ulepszenia mają obniżać barierę wejścia i zwiększać wydajność codziennej pracy.

**Grupy odbiorców:**

- Użytkownicy, którzy muszą szybko skonfigurować środowiska deweloperskie lub zdalne
- Osoby odpowiedzialne za operacje, które wykonują codzienne skrypty i łączą się z serwerami z urządzeń mobilnych
- Początkujący użytkownicy, którzy chcą poprawić doświadczenie interaktywne i uniknąć ręcznej konfiguracji

`x termux` nie zmienia wewnętrznej struktury Termuxa, ale służy jako funkcjonalne uzupełnienie, odpowiednie dla większości środowisk bez root, i pomaga ci łatwiej używać urządzeń z Androidem jako przenośnych terminali.

Więcej informacji o używaniu i wsparciu znajdziesz na [x-cmd.com](https://x-cmd.com).
