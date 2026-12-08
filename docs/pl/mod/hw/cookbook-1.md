---
url: /pl/mod/hw/cookbook-1.md
---

# WSS do nieznanej maszyny — jedno polecenie odsłania wszystkie urządzenia peryferyjne

Wchodzisz przez SSH na nieznaną maszynę i chcesz sprawdzić, jakie ma urządzenia peryferyjne — Bluetooth, kamerę, baterię, Thunderbolt... sprawdzanie ich po jednym jest żmudne. system_profiler wypluwa ścianę tekstu, a przydatne fragmenty są w niej pogrubione.

`x hw` wyciąga wszystko naraz: tabelę podsumowania wraz z interfejsami sieciowymi, więc szybko ocenisz sprzęt maszyny. Podłączyłeś coś nowego i nie masz pewności, czy zostało rozpoznane? Uruchom `x hw ls` i sprawdź.

## Szybki start

```bash
x hw          # przegląd urządzeń peryferyjnych + interfejsy sieciowe
```

![x hw](/pl/image/mod/hw.1_1.webp)

`x hw` udostępnia trzy tryby wyjścia dla różnych potrzeb:

- **Tryb domyślny**: tabela podsumowania urządzeń peryferyjnych wraz z listą interfejsów sieciowych, do szybkiego rozpoznania sprzętu maszyny
- **`x hw info`**: szczegółowe informacje o urządzeniach peryferyjnych w formacie key:value, gdy potrzebujesz konkretnych parametrów
- **`x hw ls`**: zwarta tabela z nazwami urządzeń i najważniejszymi informacjami, aby potwierdzić, czy urządzenie zostało rozpoznane

## Najczęściej zadawane pytania

### Q: Czy dane są aktualne w czasie rzeczywistym?

Nie w pełni. Dane z `system_profiler` są buforowane na 1 dzień, natomiast urządzenia HID (klawiatura, mysz, trackpad) są pobierane na bieżąco przez `ioreg`. Jeśli potrzebujesz najnowszych danych, użyj `x hw --fresh`, aby wymusić odświeżenie.

### Q: Dlaczego Linux i macOS pokazują różne urządzenia peryferyjne?

Te dwie platformy korzystają z różnych źródeł danych. macOS pobiera dane przez `system_profiler` i `ioreg`, a Linux korzysta z `/sys/class`, `bluetoothctl`, `pactl`, `ip link` i innych interfejsów. Obsługiwane typy urządzeń peryferyjnych i pola różnią się zależnie od platformy — wynika to z użytych interfejsów.
