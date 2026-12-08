---
url: /pl/mod/apt/cookbook-1.md
---

# x apt - Sprytniejsze zarządzanie pakietami Debian/Ubuntu

Tym, którzy często pracują na Debianie, Ubuntu lub ich pochodnych (takich jak Kali czy Raspberry Pi OS), polecenie `apt` jest z pewnością znane. Ale czy zdarzyło Ci się, że natywny `apt` jest trochę niewygodny, gdy szukasz pakietów, przełączasz się na lokalne mirrory albo sprawdzasz podatności? `x apt` powstało właśnie po to, żeby rozwiązać te problemy! Zawiera całą funkcjonalność `apt`, a do tego liczne ulepszenia, które sprawiają, że zarządzanie pakietami staje się wydajniejsze i przyjemniejsze.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Najważniejsze funkcje

::::ul
:::li Interaktywne przeglądanie
Pożegnij się z zalewem informacji z `apt search`. Interfejs oparty na `fzf` lub `pick` pozwala wygodnie znaleźć, obejrzeć i wybrać pakiet.
:::

:::li Zmiana mirrora jednym kliknięciem
Wbudowane wsparcie dla popularnych mirrorów (Alibaba, Tsinghua, USTC itd.). `x apt mirror` pozwala przełączyć się bez ręcznej edycji `sources.list`.
:::

:::li Skanowanie bezpieczeństwa
Zintegrowany `osv-scanner`. `x apt osv` pozwala jednym poleceniem zeskanować zainstalowane pakiety pod kątem znanych podatności, chroniąc bezpieczeństwo systemu.
:::

:::li Sprytne proxy
`x apt proxy` ułatwia konfigurowanie i zarządzanie proxy sieciowym dla operacji `apt`.
:::

:::li Bezproblemowe sudo
W operacjach wymagających uprawnień root (instalacja, aktualizacje, zmiana mirrora) `x apt` inteligentnie używa `sudo` — nie musisz go dodawać ręcznie.
:::
::::

## Interaktywne przeglądanie: przeglądaj oprogramowanie jak w sklepie z aplikacjami

Zmęczyło Cię przewijanie wyników `apt search`? Wystarczy uruchomić `x apt` (albo `x apt fz`) i spróbować!

```sh
x apt
```

Uruchamia to interfejs oparty na `fzf` (o ile Twoje środowisko go obsługuje). Możesz:

1.  **Wyszukiwanie w czasie rzeczywistym:** wpisujesz słowa kluczowe, a lista pakietów filtruje się dynamicznie.
2.  **Szczegółowy podgląd:** wybierasz pakiet, a panel po prawej pokazuje informacje z `apt show`, w tym opis, wersję i zależności, z podświetlaniem składni dla wygodnego czytania.
3.  **Szybkie akcje:** po wybraniu pakietu pojawia się menu, w którym wybierasz kolejny krok: instalacja, reinstalacja, szczegóły, a nawet otwarcie oficjalnej strony repozytorium pakietu!

![x apt](/pl/image/mod/apt.1_1.webp)

Takie interaktywne podejście znacząco podnosi skuteczność wyszukiwania i podejmowania decyzji, które oprogramowanie zainstalować.

## Pożegnij się z ręczną zmianą mirrora: łatwe przełączanie na szybszy mirror

W niektórych sieciach oficjalne źródła `apt` mogą nie być najlepszym wyborem. `x apt mirror` sprawia, że zmiana źródła jest banalnie prosta.

Najpierw zobacz, które mirrory są obecnie obsługiwane:

```sh
x apt mirror ls
```

Zobaczysz listę podobną do poniższej, zawierającą popularne mirrory i ich aliasy:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Chcesz przejść na mirror Tsinghua? Wystarczy wykonać:

```sh
x apt mirror set tuna
```

`x apt` automatycznie tworzy kopię zapasową bieżącej konfiguracji źródeł, a następnie — zależnie od Twojego systemu (Ubuntu/Debian/Kali/Raspberry Pi) i architektury — modyfikuje `/etc/apt/sources.list` lub powiązane pliki, zastępując oficjalne źródła mirrorem Tsinghua (źródła aktualizacji bezpieczeństwa zwykle pozostają oficjalne albo korzystają z wybranych mirrorów). Na końcu automatycznie uruchamia `apt update`, aby odświeżyć listę pakietów. Cały proces odbywa się bez ręcznej edycji plików, w jednym kroku! Aby przywrócić poprzednią konfigurację, użyj `x apt mirror unset`.

## Skanowanie bezpieczeństwa systemu: zapobiegaj problemom, zanim się pojawią

Czy w zainstalowanych na Twoim systemie pakietach są znane podatności? `x apt osv` pomoże Ci to sprawdzić.

```sh
x apt osv
```

To polecenie uruchamia potężne narzędzie `osv-scanner`, skanujące wszystkie pakiety zainstalowane przez `dpkg` (czyli zarządzane przez `apt`) i porównujące je z bazą OSV (Open Source Vulnerability), wypisując znalezione podatności. To kluczowe dla utrzymania bezpieczeństwa serwerów i środowisk deweloperskich.

::: tip
`x apt` mocno poprawia wrażenia z pracy z natywnym `apt` dzięki starannie przemyślanym funkcjom. Zachowuje wszystkie możliwości `apt` (nadal możesz używać `x apt update`, `x apt upgrade`, `x apt remove <package>` itd.), a jednocześnie dzięki interaktywnemu interfejsowi, wygodnemu zarządzaniu mirrorami i proxy oraz skanowaniu bezpieczeństwa czyni Cię sprawniejszym w zarządzaniu pakietami Debian/Ubuntu.
:::

Wypróbuj `x apt` już teraz i przekonaj się, jakie jest sprytniejsze i wydajniejsze zarządzanie pakietami w wierszu poleceń!
