---
url: /pl/mod/tee.md
---
# x tee

Wykonuje polecenie i zapisuje jego wyjście zarówno na stdout, jak i do pliku.

W przeciwieństwie do tradycyjnego tee przez potok, zachowuje tutaj kod wyjścia polecenia

oraz zmiany zmiennych środowiskowych dzięki technice nazwanej rury.

## Przykłady

Przykład: zbuduj i zarejestruj (zachowuje kod wyjścia dla kontroli CI)

```sh
x tee output.txt -- make build
```

Przykład: wdrożyć z logowaniem (kod wyjścia dostępny przy błędzie)

```sh
x tee deploy.log -- ./deploy.sh
```

Przykład: uruchom testy i zapisz wyniki (zachowuje stan niepowodzenia)

```sh
x tee results.txt -- pytest tests/
```

Przykład: wiele poleceń (użyj eval, aby opakować operatory powłoki)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Przykład: przechwyć zarówno stdout, jak i stderr do pliku

```sh
x tee /tmp/build.log -- make 2>&1
```

## Użycie

```sh
x tee
```