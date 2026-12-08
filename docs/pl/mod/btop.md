---
url: /pl/mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) jest monitorem zasobów wyświetlającym

wykorzystanie i statystyki procesora, pamięci, dysków, sieci i procesów.

Ten moduł preferuje lokalne polecenie btop. Jeśli nie jest dostępne,

zostanie pobrane i uruchomione przez pixi (Linux/macOS) bez instalacji,

bez wpływu na Twoje środowisko. W systemie Windows jest instalowane przez scoop.



Kluczowe funkcje analizy pamięci:
- Predefinicja 1: widok skoncentrowany na procesach ze szczegółową pamięcią każdego procesu
- Interaktywne filtrowanie: filtruj procesy po nazwie lub PID
- Sortowanie według pamięci: naciśnij 'm', aby sortować według zużycia pamięci
- Skróty klawiszowe: 'p' / 'Shift+p' przełączają między 4 widokami predefiniowanymi
- Panel pomocy: naciśnij '?' aby zobaczyć wszystkie skróty klawiszowe


::: tip 【Szybkie przełączanie widoków predefiniowanych btop】
btop udostępnia 4 widoki predefiniowane, przełączane następująco:


1. Uruchomienie z widokiem: x btop -p &lt;num&gt;

   -p 0: widok domyślny (wszystkie zasoby)

   -p 1: widok skoncentrowany na procesach (najlepszy do analizy pamięci)

   -p 2: widok skoncentrowany na procesorze

   -p 3: widok skoncentrowany na sieci


2. Przełączanie w trakcie działania:
   - Naciśnij 'p': następny widok predefiniowany
   - Naciśnij 'Shift+p': poprzedni widok predefiniowany



【Najlepsze praktyki analizy pamięci】


1. Uruchom z: x btop -p 1 (widok skoncentrowany na procesach)
2. Naciśnij 'm', aby sortować według zużycia pamięci
3. Filtruj według nazwy procesu (np. 'chrome')
4. Naciśnij '?' aby zobaczyć więcej skrótów



Typowe skróty:

  m     - Sortuj według pamięci

  c     - Sortuj według procesora

  n     - Sortuj według nazwy procesu

  /     - Filtr wyszukiwania

  f     - Zatrzymaj aktualizacje

  ?     - Panel pomocy

  q     - Zakończ
:::


## Przykłady

Uruchom btop, aby wyświetlać zasoby systemowe w czasie rzeczywistym

```sh
x btop
```

Uruchom z widokiem skoncentrowanym na procesach (najlepszy do analizy pamięci)

```sh
x btop -p 1
```

Pokaż pomoc btop

```sh
x btop -- -h
```

Uruchom z predefiniowanym widokiem skoncentrowanym na procesorze

```sh
x btop -- --preset 2
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x btop --](/pl/mod/btop/--.md) | Uruchom polecenie 'btop' bezpośrednio |
