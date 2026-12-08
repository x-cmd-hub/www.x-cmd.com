---
url: /pl/mod/usb/cookbook-1.md
---

# Szybkości urządzeń USB na pierwszy rzut oka, bez liczenia w głowie 2.0 a 3.0

Sprawdzanie urządzeń USB w macOS — wyjście `ioreg` jest praktycznie nieczytelne. `lsusb` jest lepsze, ale pokazuje szybkości jako surowe wartości. Widzisz `480000000` i sam musisz wypatrzyć, że to 480 Mbps dla USB 2.0. Liczenie w głowie tylko po to, żeby dowiedzieć się, jaką szybkością działa urządzenie.

`x usb` oznacza szybkości wprost jako 12M, 480M, 5G, 10G — odpowiedź na pierwszy rzut oka.

## Szybki start

```bash
x usb          # szczegółowe informacje + zwięzła tabela (odpowiednik x usb sum)
```

![x usb](/pl/image/mod/usb.1_1.webp)

Trzy tryby wyjścia:

- **`x usb`** (czyli **`x usb sum`**): szczegółowe informacje i zwięzła tabela razem, bez przełączania się tam i z powrotem
- **`x usb info`**: tylko szczegółowe informacje, w tym producent, nazwa produktu, wersja protokołu itd.
- **`x usb ls`**: tylko zwięzła tabela — nazwa urządzenia, producent, szybkość, numer seryjny

## Najczęściej zadawane pytania

### P: Dlaczego niektóre urządzenia nie pokazują szybkości?

Urządzenia na szynie wewnętrznej (jak touchpad MacBooka, kamera, moduł Bluetooth) korzystają z wewnętrznych połączeń USB, które mogą nie raportować standardowych szybkości USB. Takie urządzenia mogą nie pokazywać wartości szybkości na liście — to normalne. Jeśli interesują Cię tylko szybkości dysków zewnętrznych lub hubów, po prostu zignoruj te urządzenia wewnętrzne.

### P: Co oznaczają 12M, 480M, 5G, 10G?

To czytelne dla człowieka etykiety szybkości: **12M** = USB 1.x/2.0 Full Speed (12 Mbps), **480M** = USB 2.0 Hi-Speed (480 Mbps), **5G** = USB 3.0/3.1 Gen 1 (5 Gbps), **10G** = USB 3.1 Gen 2/3.2 (10 Gbps). Nie trzeba zapamiętywać numerów wersji USB — wystarczy patrzeć na szybkość.
