---
url: /pl/mod/dns/cookbook-1.md
---

# x dns - Menedżer systemu nazw domen (DNS)

Moduł `x dns` daje zestaw wygodnych narzędzi wiersza poleceń do zarządzania konfiguracją systemu nazw domen (DNS). Za pomocą prostych poleceń możesz szybko zobaczyć bieżącą konfigurację DNS, wypisać dostępne adresy DNS i odświeżyć pamięć podręczną DNS.

## Podgląd bieżącej konfiguracji DNS

Użyj polecenia `x dns` albo `x dns current`, aby szybko zobaczyć bieżącą konfigurację DNS swojego systemu:

```bash
x dns
```

Albo

```bash
x dns current
```

To polecenie wyświetla informacje takie jak adresy serwerów DNS używanych obecnie przez Twój system.


## Lista dostępnych adresów DNS

Użyj polecenia `x dns ls`, aby wypisać wszystkie dostępne adresy DNS w systemie:

```bash
x dns ls
```

To polecenie domyślnie wyświetla wyniki w formacie tabeli. Następujące parametry pozwalają wypisać wyniki w różnych formatach:

::::ul
:::: li `--json`: wypisuje wyniki w formacie JSON.
:::: li `--yml`: wypisuje wyniki w formacie YAML.
:::: li `--csv`: wypisuje wyniki w formacie CSV.
::::

Na przykład, aby wypisać wyniki w formacie JSON:

```bash
x dns ls --json
```

::: tip
Parametr `--json` ułatwia przetwarzanie wyników w skryptach.
:::


::::
::::
::::

## Odświeżanie pamięci podręcznej DNS

Użyj polecenia `x dns refresh`, aby odświeżyć pamięć podręczną DNS systemu:

```bash
x dns refresh
```

Ta operacja zapewnia, że Twój system korzysta z najnowszych rekordów DNS.


## Ustawianie konfiguracji DNS (TODO)

Polecenie `x dns set` jest obecnie w trakcie opracowywania. Przyszłe wersje będą obsługiwać ustawianie konfiguracji DNS.


## Więcej informacji

Zapraszamy na naszą stronę główną, aby dowiedzieć się więcej: [https://x-cmd.com](https://x-cmd.com)


## Przykłady

Oto kilka przykładów poleceń `x dns` wraz z ich wynikami (wynik może się różnić w zależności od systemu):

**(Zakładając, że system używa obecnie 8.8.8.8 i 8.8.4.4 jako serwerów DNS)**

**`x dns` lub `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls:`**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(Uwaga: powyższe przykładowe wyniki służą wyłącznie do celów poglądowych. Rzeczywisty wynik może się różnić w zależności od konfiguracji Twojego systemu.)**
