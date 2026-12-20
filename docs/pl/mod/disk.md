---
url: /pl/mod/disk.md
---
# x disk

Narzędzie dyskowe: zarządzanie urządzeniami i montowanie/odmontowywanie, jednolity wyjście na różnych platformach, kolory TTY i wyjście --tsv dla maszyn


::: tip Narzędzie dyskowe z zarządzaniem urządzeniami i operacjami montowania/odmontowywania
Wieloplatformowe, z obsługą kolorów TTY i wyjściem --tsv dla stat.
:::


## Przykłady

Przykład: Wyświetl pełny przegląd dysków (tabela info + stat)

```sh
x disk
```

Przykład: Wyświetl tylko informacje o sprzęcie dysków

```sh
x disk info
```

Przykład: Wyświetl podstawowe informacje o dyskach

```sh
x disk info --simple
```

Przykład: Wymuś odświeżenie pamięci podręcznej i pobierz ponownie informacje o dyskach

```sh
x disk info --fresh
```

Przykład: Wyświetl tabelę wykorzystania systemów plików

```sh
x disk stat
```

Przykład: Wyjście TSV (przyjazne skryptom)

```sh
x disk stat --tsv
```

Przykład: Wyświetl dyski i partycje

```sh
x disk ls
```

Przykład: Wysuń wszystkie dyski wymienne

```sh
x disk eject
```

Przykład: Wysuń konkretne urządzenie dyskowe

```sh
x disk eject /dev/disk3
```

Przykład: Zamontuj urządzenie w punkcie montowania

```sh
x disk mount /dev/sdb1 /mnt/usb
```

Przykład: Zamontuj urządzenie z opcjami

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

Przykład: Odmontuj zamontowany system plików

```sh
x disk umount /mnt/usb
```

Przykład: Lenie odmontowanie (nawet gdy zajęty)

```sh
x disk umount --lazy /mnt/usb
```

Przykład: Zamontuj ponownie tylko do odczytu

```sh
x disk remount /mnt/usb ro
```

Przykład: Zamontuj ponownie do odczytu i zapisu

```sh
x disk remount /mnt/usb rw
```

Przykład: Wyświetl wszystkie dostępne urządzenia i stan montowania

```sh
x disk device ls
```

Przykład: Wyświetl szczegółowe informacje o urządzeniu

```sh
x disk device info /dev/sdb
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x disk sum](/pl/mod/disk/sum.md) | Wyświetla informacje o sprzęcie fizycznych dysków, a następnie tabelę wykorzystania systemów plików (jak przy uruchomieniu "x disk" bez argumentów) |
| [x disk info](/pl/mod/disk/info.md) | Wyświetla tylko statyczne informacje o sprzęcie dysków/wolumenów — bez statystyk użycia. |
| [x disk stat](/pl/mod/disk/stat.md) | Wyświetla wykorzystanie systemów plików w formie zwięzłej tabeli, pogrupowane według dysków fizycznych. |
| [x disk ls](/pl/mod/disk/ls.md) | Wyświetla zwięzły tabelaryczny wykaz dysków i partycji. |
| [x disk eject](/pl/mod/disk/eject.md) | Wysuwa nośniki wymienne (napędy USB, dyski optyczne itp.). |
| [x disk mount](/pl/mod/disk/mount.md) | Montuje urządzenie w katalogu punktu montowania. |
| [x disk umount](/pl/mod/disk/umount.md) | Odmontowuje zamontowany system plików. |
| [x disk remount](/pl/mod/disk/remount.md) | Montuje ponownie system plików z innymi opcjami. |
| [x disk device](/pl/mod/disk/device.md) | Wyświetla lub sprawdza dostępne urządzenia blokowe. |
