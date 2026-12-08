---
url: /pl/mod/speckit.md
---
# x speckit

Moduł rozszerzeń dla Spec Kit, zaprojektowany, aby pomóc użytkownikom szybko zainstalować i używać jego głównego komponentu, CLI Specify (polecenie: specify).

Spec Kit to narzędzie do rozwoju sterowanego specyfikacją, które prowadzi programistów i narzędzia AI do standaryzacji przepływu pracy „wymóg → plan → zadanie → implementacja".

Ta metodologia ma na celu wyeliminowanie niepewności „programowania na wyczucie", zapewniając, że każdy krok procesu rozwoju jest ściśle zgodny z początkowymi celami, co prowadzi do wysoce przewidywalnych i wysokiej jakości wyników.

## Przykłady

Zainicjuj w bieżącym katalogu (interaktywny wybór AI)

```sh
x speckit init
```

Zainicjuj z asystentem Claude

```sh
x speckit init my-project --ai claude
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x speckit init](/pl/mod/speckit/init.md) | Zainicjuj nowy projekt Specify z najnowszego szablonu (równoważne z `x speckit specify init`) |
| [x speckit check](/pl/mod/speckit/check.md) | Sprawdź, czy wszystkie wymagane narzędzia są zainstalowane |
| [x speckit specify](/pl/mod/speckit/specify.md) | Użyj polecenia specify |
