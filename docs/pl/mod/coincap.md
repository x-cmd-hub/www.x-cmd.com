---
url: /pl/mod/coincap.md
---
# x coincap

CoinCap to platforma oferująca ceny w czasie rzeczywistym ponad 1 000 kryptowalut.

Dzięki API CoinCap ten moduł przenosi rozbudowane źródła danych CoinCap prosto do terminala.

Oferuje wciągające doświadczenie interaktywne (TUI) oraz elastyczne możliwości odpytywania danych, z wyjściem JSON/CSV ułatwiającym pisanie skryptów i automatyczną analizę.


::: tip
Pobierz apikey CoinCap: https://pro.coincap.io/dashboard
:::


## Przykłady

Przykład: pobierz dane rynku kryptowalut w czasie rzeczywistym z CoinCap

```sh
x coincap
```

Przykład: wyświetl dane w czasie rzeczywistym w interaktywnej aplikacji

```sh
x coincap --app
```

Przykład: wypisz dane rynkowe w formacie JSON

```sh
x coincap --json
```

Przykład: wypisz dane rynkowe w formacie CSV

```sh
x coincap --csv
```

Przykład: interaktywnie zainicjuj konfigurację API

```sh
x coincap init
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x coincap init](/pl/mod/coincap/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x coincap --cfg](/pl/mod/coincap/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey itp. |
| [x coincap --cur](/pl/mod/coincap/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
