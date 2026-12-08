---
url: /pl/mod/ccal.md
---
# x ccal

Moduł ccal to narzędzie kalendarzowe w terminalu przeznaczone dla użytkowników posługujących się chińskim.

Daje przejrzysty widok kalendarza gregoriańskiego i lunarnego, w tym terminy słoneczne,

tradycyjne święta chińskie, cykl sześćdziesięcioletni (niebiańskie dzielnice i ziemskie gałęzie),

cykl sześciodniowy oraz codzienne wskazówki almanachu o czynnościach pomyślnych i niepomyślnych.

Idealny do sprawdzania świąt chińskich lub planowania dnia według kalendarza tradycyjnego.



Gotowy dla agentów AI:
- Wyjście strukturalne (YML/TSV/CSV) zaprojektowane pod analizę AI i integrację narzędzi
- Bogate dane tiaoxiu (调休放假): święta, dni robocze w zamian za dni wolne, plany weekendów
- Offline-first: dane kalendarza lunarnego wbudowane, bez zewnętrznych API
- Dokładna konwersja dat lunarnych, w tym miesięcy przestępnych
- Planowanie świąt na cały rok dla agentów świadomych terminarza


::: tip Automatyczne wykrywanie trybu wyjścia:
- TTY (terminal): kolorowe wyjście tabelaryczne
- Pipe/brak TTY: wyjście w formacie YML lub TSV (do parsowania przez AI)

Użyj --yml&#124;--tsv&#124;--csv&#124;--tty, aby wymusić konkretny format
:::


## Przykłady

Interaktywnie wyświetl kalendarz (odpowiednik 'x ccal fz')

```sh
x ccal
```

Wyświetl kalendarz na 9 maja 2026

```sh
x ccal info --yml 2026-05-09
```

Wyświetl dzisiejszy kalendarz

```sh
x ccal t
```

Wypisz dane za maj 2026

```sh
x ccal ls --yml 2026-05
```

Wypisz dane za rok 2026

```sh
x ccal ls --yml 2026
```

Wyświetl ±7 dni wokół 9 maja 2026

```sh
x ccal around --yml 2026-05-09
```

Wyświetl nadchodzące święta i weekendy od maja 2026

```sh
x ccal tiaoxiu --yml 2026-05-01
```

Wyświetl harmonogram urlopów na najbliższe 30 dni

```sh
x ccal tiaoxiu -n 30
```

Wyświetl święta na cały rok 2026

```sh
x ccal tiaoxiu -n 365 2026-01
```

Pokaż tylko święta i dni robocze, pomiń zwykły odpoczynek weekendowy

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

Interaktywnie wyświetl terminy słoneczne, święta i dni robocze za każdy miesiąc

```sh
x ccal fzm
```

## Użycie

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cfg` | Konfiguracja nazewnictwa dni tygodnia, wyświetlania czynności pomyślnych/niepomyślnych itp. |
| `--cur` | Zarządzanie domyślnymi wartościami bieżącej sesji dla ccal |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ccal fz](/pl/mod/ccal/fz.md) | Użyj fzf do interaktywnego interfejsu kalendarza z szybkim przeskakiem do wybranego dnia lub święta |
| [x ccal fzm](/pl/mod/ccal/fzm.md) | Interaktywnie wyświetl terminy słoneczne, święta i dni robocze za każdy miesiąc |
| [x ccal fzy](/pl/mod/ccal/fzy.md) | Interaktywnie wyświetl daty świąt tradycyjnych, znaki zodiaku i miesiące przestępne każdego roku |
| [x ccal around](/pl/mod/ccal/around.md) | Wyświetl ±7 dni wokół wskazanej daty (łącznie 15 dni) z danymi kalendarza dla każdego dnia.



Dostarczane dane: data, data lunarzna, jianchu (值星), dzień tygodnia, jieqi, xiuxi (休/工), yi (宜), ji (忌), święto |
| [x ccal tiaoxiu](/pl/mod/ccal/tiaoxiu.md) | Wyświetl nadchodzące święta, weekendy i dni robocze za od wskazanej daty.



Pola wyjścia: data, dzień tygodnia, xiuxi (假/工/休), powód
- 假 = święto (święto ustawowe lub weekend sąsiadujący ze świętem)
- 工 = dzień roboczy (przeniesiony dzień pracy)
- 休 = dzień odpoczynku (zwykły weekend) |
| [x ccal info](/pl/mod/ccal/info.md) | Wyświetl szczegółowe informacje o kalendarzu dla wskazanej daty, domyślnie dzisiaj.



Dostarczane pola: data, data lunarzna, długość miesiąca księżycowego, jianchu (值星), dzień tygodnia,

bazi (干支), jieqi (节气), jieqi_next, święto, xiuxi (休/工), yi (宜), ji (忌) |
| [x ccal ls](/pl/mod/ccal/ls.md) | Wypisz dane kalendarza w różnych formatach (widok dnia/tygodnia/miesiąca/roku).



Dostarczane dane:
- Widok dnia/miesiąca: data, data lunarzna, jianchu (值星), dzień tygodnia, jieqi, xiuxi (休/工), yi (宜), ji (忌), święto
- Podsumowanie miesiąca: rok_miesiąc, lista jieqi, tiaoxiu_xiu (wolne), tiaoxiu_gong (praca)
- Widok roku: rok, xuanyuan, znak zodiaku, miesiące przestępne, chunjie, qingming, duanwu, zhongqiu |
| [x ccal update](/pl/mod/ccal/update.md) | Zaktualizuj dane zasobów ccal |
| [x ccal datadir](/pl/mod/ccal/datadir.md) | Pokaż lokalną ścieżkę danych zasobów ccal i adres URL do pobrania.

Jeśli dane nie są jeszcze zainstalowane, wypisuje wskazówkę instalacyjną i URL. |
