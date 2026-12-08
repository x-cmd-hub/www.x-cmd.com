---
url: /pl/mod/wifi/cookbook-1.md
---

# Nie tylko podgląd informacji o WiFi — skanuj, łącz się i zarządzaj zapisanymi sieciami

Polecenia WiFi w macOS są długie i trudne do zapamiętania — `networksetup` wymaga długiego ciągu parametrów tylko po to, by zeskanować, a `airport` wymaga najpierw odgrzebania jego ścieżki. Robisz pracę w terenie albo pomagasz komuś diagnozować problemy z siecią? Tych poleceń nigdy nie zapamiętasz.

`x wifi` nie tylko wyświetla informacje — skanuje, łączy się i zarządza zapisanymi sieciami. Siła sygnału jest oznaczona kolorem, więc nie musisz zgadywać, która sieć jest silniejsza.

## Szybki start

```bash
x wifi                        # informacje o karcie + dostępne sieci
```

![x wifi](/pl/image/mod/wifi.1_1.webp)

Podpolecenia uporządkowane według przeznaczenia:

- **`x wifi`**: informacje o karcie i dostępne sieci, szybki przegląd bieżącego środowiska WiFi
- **`x wifi scan`**: przeskanuje pobliskie punkty dostępowe, siła sygnału oznaczona kolorem
- **`x wifi connect SSID password`**: połączenie z WiFi bezpośrednio
- **`x wifi prefer ls`**: wypisz wszystkie zapisane sieci

## Najczęściej zadawane pytania

### P: Wiele SSID pojawia się jako `<redacted>` w wynikach skanowania?

To ograniczenie prywatności w macOS. Od macOS 10.15 aplikacje bez włączonej usługi Lokalizacja nie mogą uzyskiwać dostępu do SSID sieci WiFi. Rozwiązanie: przejdź do Ustawienia systemowe → Prywatność i bezpieczeństwo → Usługa Lokalizacja i włącz usługę Lokalizacja dla swojej aplikacji terminalowej (Terminal, iTerm2 itd.).

### P: Jaka jest różnica między stat a scan?

- **`x wifi stat`**: pokazuje wszystkie dostępne sieci (bieżące połączenie i zeskanowane), z bieżącym połączeniem oznaczonym przez `*` w kolumnie CUR, a także informacje o typie karty i jej stanie
- **`x wifi scan`**: skanuje tylko pobliskie sieci, z dodatkową kolumną SAVED oznaczającą sieci znane i preferowane
- Krótko: stat odpowiada na pytanie „z czym jestem połączony”, a scan — „co jest w pobliżu”

### P: Jak połączyć się z siecią firmową (EAP / 802.1X)?

`x wifi connect` obsługuje obecnie tylko WPA/WPA2 Personal (standardowe uwierzytelnianie hasłem). Nie obsługuje firmowego uwierzytelniania EAP/802.1X (takiego jak PEAP, EAP-TLS, EAP-TTLS itd.).
