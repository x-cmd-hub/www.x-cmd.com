---
url: /pl/mod/display/cookbook-1.md
---

# Wiele monitorów cię dezorientuje? x display układa je w jednej tabeli

Podłączenie wielu monitorów oznacza, że ustalenie, który jest który, jaka jest jego rozdzielczość i przez jaki port jest podłączony, wymaga grzebania w ustawieniach systemu — i wielu godzin klikania. Diagnozowanie problemów z wyświetlaczem jest jeszcze trudniejsze — macOS nie ma polecenia, które sprawdzi jasność każdego ekranu w czasie rzeczywistym.

`x display` układa to wszystko w jednej tabeli.

## Szybki start

```bash
x display          # szczegółowe informacje + zwarta tabela
```

![x display](/pl/image/mod/display.1_1.webp)

Dwa tryby do przełączania:

- **`x display`**: szczegółowe informacje i zwarta tabela razem, najpełniejszy widok
- **`x display ls`**: tylko zwarta tabela — rozdzielczość, częstotliwość odświeżania, typ połączenia, oznaczenie monitora głównego
- **`x display stat`**: bieżąca jasność każdego ekranu

## Najczęściej zadawane pytania

### Q: Dlaczego info pokazuje inną rozdzielczość niż ta, którą widzę?

Wyświetlacze Retina w macOS posługują się dwoma pojęciami: „rozdzielczość logiczna” i „rozdzielczość w pikselach fizycznych”. Ustawienia systemowe pokazują rozdzielczość logiczną (na przykład 2560x1440), a `x display info` pokazuje również rozdzielczość w pikselach (na przykład 5120x2880). Obie są powiązane czynnikiem 2 — to nie jest błąd wyświetlacza.

### Q: Brakuje jasności dla ekranu w stat?

`x display stat` pobiera jasność przez CoreDisplay API (macOS) albo xrandr (Linux). Niektóre zewnętrzne monitory nie obsługują odpytywania jasności (zwłaszcza starsze modele HDMI), więc dla tych ekranów wartości jasności będą brakować. Szczegóły znajdziesz w sekcji „DDC/CI and brightness control” powyżej.

### Q: Jakie są typy połączeń?

`x display` pokazuje typ połączenia monitora. Najczęstsze to: **HDMI**, **USB-C / DisplayPort** (USB-C Alt Mode), **Thunderbolt**. Dokładny typ zależy od rzeczywistego połączenia monitora z kablem, pobranego przez `system_profiler` na macOS.

### Q: Nowy monitor nie pojawia się na liście po podłączeniu w locie?

Dane o wyświetlaczach są buforowane. Po podłączeniu w locie użyj flagi `--fresh`, aby wymusić odświeżenie:

```bash
x display ls --fresh       # wykryj ponownie wszystkie wyświetlacze
```
