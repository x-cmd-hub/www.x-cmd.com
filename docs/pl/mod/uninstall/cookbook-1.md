---
url: /pl/mod/uninstall/cookbook-1.md
---

# x uninstall - Asystent do odinstalowywania oprogramowania na różnych platformach

W codziennej pracy w wierszu poleceń często korzystamy z różnych menedżerów pakietów (takich jak `brew`, `apt`, `scoop` itd.), aby instalować narzędzia i oprogramowanie. Z czasem zarządzanie tymi rozproszonymi instalacjami — zwłaszcza ich odinstalowywanie — staje się kłopotliwe. Trzeba pamiętać, który menedżer użyto do instalacji danego pakietu, i szukać odpowiadającego mu polecenia odinstalowującego.

Polecenie `x uninstall` powstało właśnie po to, żeby rozwiązać ten problem. Daje ujednolicony interfejs i spójny przepływ pracy, dzięki którym szybko znajdziesz i odinstalujesz oprogramowanie zainstalowane na różne sposoby, a nawet odinstalujesz samo `x-cmd`.

## Odinstalowywanie interaktywne: zarządzanie oprogramowaniem w jednym miejscu

Gdy zapominasz, który menedżer pakietów zainstalował dane oprogramowanie, albo chcesz przejrzeć, co obecnie jest zainstalowane w systemie i da się tym zarządzać przez `x-cmd`, najwygodniej po prostu uruchomić `x uninstall`.

```sh
x uninstall
```

Po wykonaniu tego polecenia `x uninstall` uruchamia interaktywny interfejs aplikacji. Stara się wypisać zainstalowane oprogramowanie z różnych menedżerów pakietów (takich jak Homebrew, APT, Scoop itd., zależnie od Twojego systemu i tego, co jest zainstalowane). Możesz wygodnie przeglądać tę listę, wybrać oprogramowanie, które chcesz obsłużyć, a następnie zdecydować, czy je odinstalować, czy obejrzeć szczegółowe informacje o instalacji.

![1](/pl/image/mod/uninstall.1_1.webp)

To interaktywne podejście bardzo upraszcza zarządzanie oprogramowaniem: pozwala wykonać operację odinstalowania bez zapamiętywania skomplikowanych poleceń — wystarczy wskazać i kliknąć.

## Odinstalowywanie precyzyjne: wskaż menedżera pakietów i oprogramowanie

Jeśli wiesz dokładnie, które oprogramowanie chcesz usunąć i który menedżer pakietów je zainstalował, możesz użyć podpolecenia `rm`, aby szybko i precyzyjnie je odinstalować.

Na przykład, aby odinstalować pakiet `bat` zainstalowany przez `brew`:

```sh
x uninstall rm brew bat
```

To polecenie bezpośrednio wywołuje funkcję odinstalowującą `brew`, aby usunąć `bat`. Podstawowy format to:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
Ta metoda sprawdza się w skryptach albo gdy masz jasny cel i chcesz wykonać zadanie w jednym kroku, bez wchodzenia do interfejsu interaktywnego
:::

## Odinstalowywanie x-cmd: bezpieczne usunięcie samego siebie

Jeśli zdecydujesz, że przestajesz używać `x-cmd`, `x uninstall` daje też opcję odinstalowania samego siebie.

```sh
x uninstall self
```

Wykonanie tego polecenia poprowadzi Cię przez proces odinstalowania `x-cmd`. Ponieważ jest to operacja o istotnym znaczeniu (usunie pliki rdzenia `x-cmd` i powiązane konfiguracje), `x uninstall self` zwykle pokazuje czytelne komunikaty i kroki potwierdzenia, abyś rozumiał konsekwencje i nie wykonał operacji przypadkiem.

![2](/pl/image/mod/uninstall.1_2.webp)

::: warning
Odinstalowanie x-cmd jest nieodwracalne. Przeprowadź tę operację z ostrożnością.
:::

---

Podsumowując, `x uninstall` daje potężny i wygodny ujednolicony punkt wejścia do zarządzania oprogramowaniem wiersza poleceń z różnych źródeł i jego odinstalowywania za pośrednictwem interfejsu interaktywnego. Niezależnie od tego, czy chodzi o codzienną konserwację, czy o precyzyjne operacje, pozwala sprawnie wykonać zadanie.
