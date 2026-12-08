---
url: /pl/mod/writer.md
---
# x writer

Przetwarzanie tekstu za pomocą modeli AI

## Przykłady

Przetłumacz na chiński za pomocą AI

```sh
echo hello world | @zh
```

Przetłumacz na chiński za pomocą AI

```sh
@zh hello world
```

Przetłumacz na hiszpański za pomocą AI

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

Wygeneruj streszczenie tekstu po chińsku

```sh
cat ./txt | @zh abs
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x writer init](/pl/mod/writer/init.md) | Zainicjuj konfigurację proxy w trybie interaktywnym |
| [x writer --cfg](/pl/mod/writer/--cfg.md) | Zarządzanie konfiguracją modelu AI i domyślnym zachowaniem |
| [x writer abs](/pl/mod/writer/abs.md) | Napisać streszczenie tekstu |
| [x writer refine](/pl/mod/writer/refine.md) | Wyszlifować tekst |
| [x writer expand](/pl/mod/writer/expand.md) | Rozwiń tekst |
| [x writer tran](/pl/mod/writer/tran.md) | Przetłumacz tekst |
| [x writer explain](/pl/mod/writer/explain.md) | Wyjaśnij tekst |
| [x writer polish](/pl/mod/writer/polish.md) | Wyszlifować tekst, aby zdania były bardziej eleganckie i przyjemne |
