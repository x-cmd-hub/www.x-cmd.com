---
url: /pl/mod/dnf/cookbook-1.md
---

# x dnf - Poprawa wrażeń z zarządzaniem pakietami w Fedora/CentOS

Dla użytkowników Fedory lub CentOS (i innych dystrybucji opartych na RPM) `dnf` to podstawowe narzędzie codziennego zarządzania pakietami. Polecenie `x dnf` wzbogaca natywny `dnf` o zestaw usprawnień, których celem jest uproszczenie typowych operacji, poprawa wydajności i wrażeń użytkownika — szczególnie w środowiskach ze słabym łączem lub przy częstym przełączaniu źródła mirror.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## Interaktywne odkrywanie: łatwe znajdowanie i instalowanie pakietów

Zmęczył Ci się schemat `dnf search`, a potem `dnf install`? `x dnf` daje potężny interaktywny interfejs, w którym wyszukiwanie pakietów, oglądanie informacji i instalacja odbywają się w jednym widoku.

Wystarczy wpisać w terminalu:

```bash
x dnf
```

Domyślnie `x dnf` uruchamia interfejs wyszukiwania rozmytego opartego na `fzf` (jeśli w systemie jest zainstalowany `fzf`). Możesz od razu wpisywać słowa kluczowe, aby filtrować listę pakietów.

::: tip
Jeśli w systemie nie ma zainstalowanego `fzf`, `x dnf` automatycznie przełączy się na `dmenu` lub inne alternatywy.
:::

W tym interfejsie:

::::ul
:::li **Wyszukiwanie w czasie rzeczywistym**: wpisz znaki, aby filtrować listę pakietów w czasie rzeczywistym.
:::li **Podgląd informacji**: po wybraniu pakietu prawe okno wyświetla wynik `dnf info`, dzięki czemu szybko rozumiesz szczegóły pakietu.
:::li **Wybór działania**: po naciśnięciu Enter i wybraniu pakietu pojawia się menu, z którego wybierasz następne działanie:
   - **Install**: instaluje wybrany pakiet.
   - **Reinstall**: instaluje ponownie wybrany pakiet.
   - **Info**: ponownie wyświetla szczegółowe informacje o pakiecie.
   - **Browse repo**: otwiera stronę pakietu w przeglądarce na witrynie Fedora Packages.
   - **dnf --help**: wyświetla natywną pomoc dnf.
   - **EXIT**: wyjście.
:::

Ten interaktywny interfejs bardzo upraszcza znajdowanie i instalowanie nowego oprogramowania, zwłaszcza gdy nie jesteś pewien dokładnej nazwy pakietu.

:::
:::
::::

## Wygodne zarządzanie źródłem mirror

Dostęp do oficjalnych repozytoriów Fedory/CentOS z Chin bywa wolny. Przełączenie na krajowe źródła mirror to częsta optymalizacja. `x dnf` sprawia, że ten proces jest wyjątkowo prosty.

### Podgląd dostępnych źródeł mirror

`x-cmd` ma wstępnie skonfigurowane niektóre popularne krajowe źródła mirror. Możesz je wypisać następującym poleceniem:

```bash
x dnf mirror ls
```

Wynik będzie wyglądał tak:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

Wypisuje to kod mirrora, adres URL i nazwę.

### Przełączenie źródła mirror jednym kliknięciem

Chcesz przejść na mirror Aliyun? Wystarczy wykonać:

```bash
x dnf mirror set ali
```

`x dnf` automatycznie wykona następujące operacje:

::::ol
:::li **Kopia zapasowa**: wykonuje kopię bieżących plików `/etc/yum.repos.d/fedora.repo` i `/etc/yum.repos.d/fedora-updates.repo` (na wypadek potrzeby przywrócenia).
:::li **Modyfikacja konfiguracji**: modyfikuje pliki konfiguracyjne repozytoriów, zakomentowuje linie `metalink`, włącza i modyfikuje `baseurl`, aby wskazywał na odpowiedni adres mirrora Aliyun.
:::li **Obsługa uprawnień**: jeśli bieżący użytkownik nie ma bezpośrednich uprawnień do modyfikacji plików konfiguracyjnych, `x dnf` zapyta i użyje `sudo`, aby wykonać modyfikację.
:::li **Odświeżenie pamięci podręcznej**: automatycznie wykonuje `dnf clean all` i `dnf makecache --refresh`, aby wyczyścić starą pamięć podręczną i zastosować nowe źródło mirror.
:::

::: warning
Przełączenie źródła mirror zmodyfikuje pliki konfiguracji repozytoriów systemu. Upewnij się, że rozumiesz skutek tych zmian, zanim przejdziesz dalej. `x dnf` automatycznie tworzy kopię zapasową oryginalnych plików konfiguracyjnych; w razie potrzeby możesz je przywrócić ręcznie.
:::

Podobnie możesz zastąpić `ali` przez `tuna`, `huawei` lub inne kody wypisane przez `x dnf mirror ls`, aby przejść na odpowiednie źródło mirror.

:::
:::
:::
::::

## Podsumowanie

`x dnf` to potężny asystent natywnego `dnf`, który dzięki interaktywnej przeglądarce pakietów i wyjątkowo uproszczonemu zarządzaniu źródłem mirror znacząco podnosi wydajność i wygodę zarządzania pakietami w systemach Fedora/CentOS. Niezależnie od tego, czy chcesz szybko znaleźć i zainstalować oprogramowanie, czy zoptymalizować prędkość pobierania, `x dnf` oszczędzi ci sporo czasu i wysiłku. Wypróbuj `x dnf` i doświadcz płynniejszego zarządzania pakietami!
