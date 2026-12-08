---
url: /pl/mod/route/cookbook-1.md
---

# x route - podgląd tabeli routingu

Polecenie `x route` służy do wyświetlania informacji o tabeli routingu systemu. Udostępnia kilka formatów wyjścia, dzięki czemu użytkownik może w razie potrzeby wybrać odpowiedni sposób prezentacji.

## Szybki start

Najprostsze użycie to bezpośrednie uruchomienie polecenia `x route`:

```bash
x route
```

To wyświetli informacje o tabeli routingu w formacie domyślnym (zwykle w formie tabeli).

## Opcje formatu wyjścia

Polecenie `x route` obsługuje kilka formatów wyjścia, które można wskazać za pomocą poniższych opcji:

::::ul
:::li `-c` lub `--csv`
Wypisuje tabelę routingu w formacie CSV (Comma Separated Values). Format CSV jest wygodny przy importowaniu do arkusza kalkulacyjnego w celu przetwarzania i analizy
```bash
x route --csv
```
:::

:::li `-t` lub `--tsv`
Wypisuje tabelę routingu w formacie TSV (Tab Separated Values). Format TSV jest podobny do CSV, ale używa tabulatorów jako separatorów
```bash
x route --tsv
```
:::

:::li `-r` lub `--raw`
Wypisuje tabelę routingu w formacie surowych danych. Pokazuje surową strukturę danych informacji o routingu, co sprawia, że nadaje się do przetwarzania programistycznego
```bash
x route --raw
```
:::
::::

## Przykłady

Oto kilka przykładów poleceń `x route` wraz z ich wyjściem:

**Wyjście domyślne (format tabeli):**

```bash
x route
```

**(Przykładowe wyjście)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**Wyjście CSV:**

```bash
x route --csv
```

**(Przykładowe wyjście)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**Wyjście surowych danych:**

```bash
x route --raw
```

**(Przykładowe wyjście — konkretny format zależy od implementacji, pokazany tutaj tylko jako przykład)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## Uwagi

::: tip
- To polecenie zależy od interfejsu pobierania informacji o tabeli routingu udostępnianego przez system operacyjny.
- Konkretna zawartość formatów wyjścia może się różnić w zależności od systemu operacyjnego.
:::
