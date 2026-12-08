---
url: /pl/mod/pacman/cookbook-1.md
---

# x pacman - interaktywne wyszukiwanie i zarządzanie oprogramowaniem, zmiana mirrora jednym kliknięciem

## Interaktywne narzędzie do wyszukiwania oprogramowania

`pacman` to menedżer pakietów Arch Linux i jego dystrybucji pochodnych (takich jak Manjaro, EndeavourOS, ArcoLinux), używany do instalowania, aktualizacji i zarządzania pakietami oprogramowania. Obsługuje zarówno pakiety binarne, jak i lokalnie kompilowane pakiety AUR (z pomocnikami AUR).

Aby podnieść skuteczność wyszukiwania i zarządzania oprogramowaniem, `x pacman` udostępnia interaktywną aplikację opartą na `fzf`, w której użytkownicy mogą szybko znaleźć i obejrzeć różne narzędzia oraz informacje o ich instalacji.

::: tip
Jeśli `fzf` nie jest zainstalowany w twoim środowisku, to przy wykonaniu polecenia `x pacman` `x-cmd` automatycznie pobierze i uruchomi `fzf` — nie trzeba go instalować wcześniej
:::

```sh
x pacman
```

![x pacman](/pl/image/mod/pacman.1_1.webp)

![x pacman](/pl/image/mod/pacman.1_2.webp)

W aplikacji interaktywnej możesz użyć wyszukiwania rozmytego, aby znaleźć narzędzia:

::::ul
:::li Lewe okno
Wyświetla nazwy pakietów narzędzi
:::

:::li Prawe okno
Wyświetla informacje powiązane z narzędziami, takie jak wersja, zależności itd.
:::

:::li Następne kroki
Po wybraniu oprogramowania i naciśnięciu Enter pojawia się menu szybkich operacji kolejnego kroku, np. instalacja lub usunięcie oprogramowania
:::
::::

Takie interaktywne podejście pozwala sprawnie wyszukiwać pakiety i zarządzać nimi w systemie, bez zapamiętywania złożonych poleceń pacman.

## Szybka zmiana mirrorów pacman

pacman domyślnie korzysta ze źródeł mirrorów skonfigurowanych w systemie, ale poszczególne mirrory regionalne różnią się szybkością i stabilnością.

Aby pobieranie było szybsze i bardziej stabilne, możesz użyć poniższego polecenia, aby zmienić źródło mirrorów. Na przykład, aby ustawić źródło mirrorów pacman na Tsinghua University Mirror (TUNA):

```sh
x pacman mirror set tuna
```

![x pacman](/pl/image/mod/pacman.1_3.webp)

Po wykonaniu powyższego polecenia `x pacman` automatycznie zaktualizuje plik konfiguracyjny `/etc/pacman.d/mirrorlist` i **odświeży bazę pakietów**.

Ponadto `x pacman` obsługuje ustawianie wielu źródeł mirrorów, w tym Alibaba Cloud, University of Science and Technology of China (USTC) i inne. Wszystkie dostępne źródła mirrorów możesz zobaczyć poleceniem `x pacman mirror ls`.

::: tip
Użyj `x pacman mirror ls`, aby zobaczyć wszystkie dostępne źródła mirrorów
:::

---
[Więcej] Aby dowiedzieć się więcej o module pacman, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/pacman
