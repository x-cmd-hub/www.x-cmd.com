---
url: /pl/mod/date/dump.md
---
# x date dump

Formatuje bieżący czas lub znacznik czasu; gdy --&lt;fmt&gt; jest pominięty, używany jest ISO

## Przykłady

Przykład: wypisz bieżący czas w formacie ISO (domyślne dla dump)

```sh
x date dump
```

Przykład: jawnie zażądaj formatu ISO dla bieżącego czasu

```sh
x date dump --iso
```

Przykład: format ISO z zerową strefą czasową UTC

```sh
x date dump --iso0
```

Przykład: format tekstowy, odpowiedni dla nazw plików

```sh
x date dump --str
```

Przykład: format nazwy zmiennej

```sh
x date dump --varname
```

Przykład: format nazwy zmiennej UTC (bez przesunięcia strefy czasowej)

```sh
x date dump --varname0
```

Przykład: krótki identyfikator UTC

```sh
x date dump --vlid
```

Przykład: wyjście w formacie RFC 3339

```sh
x date dump --rfc
```

Przykład: format nagłówka e-mail (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

Przykład: wyjście w niestandardowym formacie w stylu strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Przykład: wyjście w formacie czasu Go

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

Przykład: konwertuj znacznik czasu na ISO (sekundy/milisekundy/dziesiętne)

```sh
x date dump --iso 1743038674
```

Przykład: konwertuj znacznik czasu na format tekstowy

```sh
x date dump --str 1743038674
```

Przykład: konwertuj znacznik czasu na format nazwy zmiennej

```sh
x date dump --varname 1743038674
```

Przykład: konwertuj znacznik czasu na krótki identyfikator UTC

```sh
x date dump --vlid 1743038674
```

Przykład: określ przesunięcie strefy czasowej dla wyjścia

```sh
x date dump --offset '+0000' --iso
```

Przykład: dodaj 1 dzień do bieżącego czasu, a następnie sformatuj

```sh
x date dump -v 1d --iso
```

Przykład: odwrotnie, wypisz surowe sekundy epoch

```sh
x date dump --second 1743038674
```

## Użycie

```sh
x date dump [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Opcjonalny znacznik czasu (sekundy/milisekundy/dziesiętne); gdy pominięty, używany jest bieżący czas |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--iso` | Format ISO YYYY-MM-DDThh:mm:ss+tz |
| `--str` | Format tekstowy YYYY-MM-DD_hh:mm:ss+tz (odpowiedni dla nazw plików) |
| `--varname` | Format nazwy zmiennej YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | krótki identyfikator UTC YYMMDD_hhmmss (identyfikator o zmiennej długości) |
| `--rfc` | Format RFC 3339 YYYY-MM-DD hh:mm:ss+tz (zgodny z ISO 8601, rozdzielony spacją) |
| `--email` | Format nagłówka e-mail (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | Niestandardowy ciąg formatu strftime; obsługuje %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Format czasu Go (odwołanie 2006-01-02 15:04:05 MST); automatycznie tłumaczony na --fmt |
| `--offset` | Jawne przesunięcie strefy czasowej (np. +0800 / -0500 / +0000); gdy pominięte, używana jest strefa systemowa |
| `--second` | Odwrotnie: wypisz surowe sekundy epoch (inne flagi --&lt;fmt&gt; dają ciągi dat) |
| `-v` | Zastosuj przesunięcie czasu (jednostki humantime: 1d/2h/30m/1y1mo lub surowe sekundy), a następnie sformatuj |
