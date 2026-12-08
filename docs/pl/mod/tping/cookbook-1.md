---
url: /pl/mod/tping/cookbook-1.md
---

# x tping - Testowanie portów TCP z wizualnym wynikiem, bez instalacji

Polecenie `ping` korzysta z protokołu ICMP i nie potrafi bezpośrednio testować portów TCP. W tym miejscu pojawia się `x tping`.

`x tping` daje proste rozwiązanie do testowania łączności i opóźnień portów TCP na zdalnych hostach, w trzech trybach wizualizacji: mapa ciepła, wykres słupkowy i widok szczegółowy.

## Wynik w trybie mapy ciepła

Ten tryb generuje mapę ciepła na podstawie czasu opóźnienia. Jaśniejsze kolory oznaczają niższe opóźnienie, a ciemniejsze — wyższe (XXX oznacza żądania oczekujące).

Uruchom poniższe polecenie, aby szybko sprawdzić łączność z portem 80 hosta `bing.com` i wyświetlić wyniki jako mapę ciepła:

```sh
x tping -m bing.com
```

![x tping -m](/pl/image/mod/tping.1_m.webp)

::: tip
Oprócz mapy ciepła wynik zawiera adres IP hosta docelowego, liczbę prób połączenia, średni czas połączenia oraz inne statystyki
:::

## Wynik w trybie szczegółowym

Aby uzyskać bardziej szczegółową listę danych, użyj trybu szczegółowego, który wypisuje wyniki pingu.

```sh
x tping bing.com
```

![x tping](/pl/image/mod/tping.1.webp)

To polecenie wyświetla wyniki pingu portu 80 hosta `bing.com` w formacie listy.

Poza domyślnym portem 80 możesz wskazać inny port, dopisując po adresie hosta docelowego `:` i numer portu. Na przykład:

```sh
x tping bing.com:443
```

## Wynik w trybie wykresu słupkowego

Tryb wykresu słupkowego za pomocą wysokości i koloru słupków przedstawia czas opóźnienia. Niższe opóźnienie daje wyższe, jaśniejsze słupki, a wyższe — niższe i ciemniejsze (X oznacza żądania oczekujące).

```sh
x tping -b bing.com
```

![x tping -b](/pl/image/mod/tping.1_b.webp)

::: info
x tping obsługuje trzy tryby wizualizacji wyniku: mapę ciepła, wykres słupkowy i widok szczegółowy
:::

---
[Więcej] Aby dowiedzieć się więcej o module tping, odwiedź x-cmd.com/mod/tping
