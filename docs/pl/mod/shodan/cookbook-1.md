---
url: /pl/mod/shodan/cookbook-1.md
---

# x shodan - interfejs wiersza poleceń Shodan

`x shodan` to interfejs wiersza poleceń Shodana oparty na `x-cmd`, który pozwala wygodnie korzystać z API Shodana do przeszukiwania i analizy informacji o sieci. Jest zaimplementowany przede wszystkim w posix shell, awk i curl.

## Konfiguracja początkowa i klucz API

Zanim zaczniesz używać `x shodan`, potrzebujesz klucza API Shodana. Klucz API uzyskasz na [oficjalnej stronie Shodana](https://account.shodan.io/).

Po uzyskaniu klucza możesz skonfigurować go na dwa sposoby:

**Metoda 1: inicjalizacja interaktywna**

Uruchom polecenie `x shodan init`, a program poprosi cię o podanie klucza API i zapisze go w lokalnym pliku konfiguracyjnym.

```bash
x shodan init
```

**Metoda 2: konfiguracja z wiersza poleceń**

Użyj parametru `--cfg`, aby bezpośrednio wskazać klucz API:

```bash
x shodan --cfg key=<your_API_key>
```

Parametrem `--cfg` możesz też skonfigurować proxy:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

Podgląd bieżącej konfiguracji:

```bash
x shodan --cfg cat
```

## Główne funkcje

`x shodan` oferuje bogatą funkcjonalność, obejmującą większość możliwości API Shodana, w tym między innymi:

### Wyszukiwanie informacji o hostach

Użyj polecenia `host`, aby przeszukać informacje o hostach. Możesz podać różne kryteria wyszukiwania:

```bash
x shodan host <search_keyword>
```

Na przykład, aby znaleźć wszystkie hosty z otwartym portem 22:

```bash
x shodan host port:22
```

Polecenie `--|search` to skrót od `x shodan host search`:

```bash
x shodan --|search port:22
```

Parametrem `--facet` możesz wskazać atrybuty, dla których chcesz otrzymać informacje zbiorcze:

```bash
x shodan --|search --facet country,os port:22
```

Lista wszystkich dostępnych aspektów wyszukiwania:

```bash
x shodan --|search facet
```

Lista wszystkich opcji filtrowania dostępnych w wyszukiwaniu:

```bash
x shodan --|search filter
```

### Pobieranie bieżącego adresu IP

Użyj polecenia `ip` lub `myip`, aby pobrać zewnętrzny adres IP bieżącego hosta:

```bash
x shodan ip
```

### Odpytywanie bazy InternetDB

Użyj polecenia `idb` lub `internetdb`, aby pobrać z bazy Internet Shodana informacje o wskazanym adresie IP:

```bash
x shodan idb <IP_address>  # np.: x shodan idb 8.8.8.8
```

Jeśli nie podasz adresu IP, program automatycznie użyje `x shodan ip`, aby pobrać zewnętrzny adres IP bieżącego hosta i go odpytać.

### Zapytania DNS

Użyj polecenia `dns`, aby pobrać adres IP odpowiadający nazwie domeny:

```bash
x shodan dns res <domain>  # np.: x shodan dns res google.com
```

### Wyszukiwanie w Shodanie przez DuckDuckGo

`x shodan` udostępnia dwa skróty, które pozwalają użyć DuckDuckGo do przeszukiwania oficjalnej strony Shodana:

- `x shodan :|ddgo <keyword>`: szuka powiązanych informacji na oficjalnej stronie Shodana.
- `x shodan ::|ddai <keyword>`: używa DuckDuckGo i modułu AI, aby podsumować treści związane z oprogramowaniem Shodan.

### Pozostałe możliwości

`x shodan` oferuje też wiele innych funkcji, takich jak:

::::ul
:::li Zarządzanie skanami (scan)
Twórz, zarządzaj i przeglądaj zadania skanowania Shodana
:::

:::li Zarządzanie alertami sieciowymi (alert)
Twórz, zarządzaj i przeglądaj alerty sieciowe
:::

:::li Analiza trendów (trend)
Przeglądaj comiesięczne analizy historycznych wyników Shodana
:::

:::li Sprawdzanie CVE (cve)
Sprawdź, czy konkretny produkt ma podatności
:::

:::li Zapytania CPE (cpe)
Pobierz słownik CPE 2.3 na podstawie wskazanych produktów
:::

:::li Informacje geograficzne (geo)
Ping lub zapytanie DNS z różnych lokalizacji geograficznych
:::

:::li Zapytanie wyszukiwania (query)
Wykonaj zaawansowane zapytania wyszukiwania
:::

:::li Zarządzanie kontem (account management)
Zobacz stan konta, skonfiguruj proxy i inne
:::
::::

## Więcej informacji

Szczegółowe metody użycia i przykłady znajdziesz w poleceniu `x shodan --help` lub na [dokumentacji x-cmd](https://x-cmd.com/) (do uzupełnienia).

::: warning
Pamiętaj, że korzystanie z API Shodana wymaga przestrzegania jego warunków usługi i polityk
:::
