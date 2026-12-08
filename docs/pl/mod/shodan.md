---
url: /pl/mod/shodan.md
---
# x shodan

Interfejs wiersza poleceń shodan jest napędzany przez x-cmd i głównie korzysta z posix shell, awk oraz curl.


::: tip
- Pobierz klucz API shodan: https://account.shodan.io/
- W środowisku interaktywnym użyj `x shodan init`, aby zainicjalizować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x shodan --cfg key=<apikey>`, aby dodać klucz dostępu.
:::


## Przykłady

Pobierz informacje o portach dla adresów IP 8.8.8.8 i 1.1.1.1 na portach 53/dns-udp i 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Znajdź adresy IP podanych nazw hostów google.com i facebook.com

```sh
x shodan dns res google.com facebook.com
```

Pobierz informacje o hostach z portem 22

```sh
x shodan host download port:22
```

Otwórz stronę internetową Shodan w przeglądarce i wyszukaj istotne informacje o 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Przeszukaj internet w poszukiwaniu portu 443 i protokołu https za pomocą Shodan

```sh
x shodan scan add --protocol https --port 443
```

Otwórz stronę internetową Shodan w przeglądarce i wyszukaj istotne informacje o 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Użyj Shodan, aby wyszukać baidu.com i przefiltrować wyniki według fasety (wymiaru) "80"

```sh
x shodan search --facet 80 baidu.com
```

Znajdź adresy IP podanych nazw hostów google.com i facebook.com

```sh
x shodan dns res google.com facebook.com
```

Zapytania ping do hostów docelowych 8.8.8.8 i 4.4.4.4 z wielu lokalizacji geograficznych

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

Zapytania DNS do hosta docelowego google.com z wielu lokalizacji geograficznych

```sh
x shodan geo dns google.com
```

Interaktywny interfejs do wyświetlania szczegółów alertu sieciowego

```sh
x shodan alert ls
```

Wyświetl dane w tabeli terminala

```sh
x shodan alert trigger ll
```

Dodaj wskazany wyzwalacz do wskazanego &lt;Alert ID&gt;. Ten wyzwalacz będzie monitorował port 22 hosta docelowego 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Użyj Shodan, aby pobrać dane dotyczące Apple (domyślnym plikiem jest x_shodan_data.json)

```sh
x shodan download --limit 10 apple
```

Wyodrębnij informacje o portach z pobranych danych i wypisz wyniki w formacie CSV

```sh
x shodan host csv -f x_shodan_data.json port
```

Spółki notowane w USA

```sh
x shodan entitydb ls
```

Wyszukaj informacje o GOOGL Inc. w bazie danych sieci

```sh
x shodan entitydb search GOOGL
```

Pobierz liczbę wyszukiwań każdego miesiąca przy kryterium wyszukiwania port 22

```sh
x shodan trend search port:22
```

Zwróć listę faset, których można użyć do uzyskania podziału najwyższych wartości właściwości

```sh
x shodan trend facets
```

Szukaj zapytań powiązanych z 80

```sh
x shodan query search 80
```

Pobierz bieżący adres IP

```sh
x shodan ip
```

ping 8.8.8.8

```sh
x shodan ping 8.8.8.8
```
## Wprowadzenie







### O Shodanie



Shodan to wyszukiwarka, ale zamiast wyszukiwać strony internetowe, przeszukuje urządzenia i systemy podłączone do internetu (takie jak komputery, serwery, routery, kamery internetowe, sygnalizatory świetlne, urządzenia inteligentnego domu i wiele innych). Można go traktować jako "Google" internetu rzeczy, tyle że zamiast stron WWW zajmuje się urządzeniami.



Oto kilka kluczowych funkcji Shodana:


- Ujawnia informacje o podłączonych urządzeniach. Shodan powie ci lokalizację urządzenia, jego adres IP, system operacyjny, otwarte porty, uruchomione usługi, a nawet to, kto za nim stoi.
- Pozwala wykrywać luki bezpieczeństwa. Hakerzy mogą używać Shodana do znajdowania źle skonfigurowanych urządzeń lub urządzeń ze znanymi podatnościami, ale badacze bezpieczeństwa i firmy również mogą go używać do identyfikowania i naprawiania podatności we własnych systemach.
- Daje wgląd w trendy związane z podłączeniem do internetu. Badacze i firmy mogą śledzić popularność poszczególnych typów urządzeń, ich lokalizacje i sposób użytkowania.



Shodan udostępnia bogate [API](https://developer.shodan.io/api) oraz [SDK](https://developer.shodan.io/api/clients) w różnych językach, co czyni go świetnym wyborem do dalszego rozwoju i użytkowania.



## Oficjalny Shodan CLI zaimplementowany w Pythonie



Oficjalny Shodan CLI jest zaimplementowany w Pythonie, a użytkownicy mogą go zainstalować przez pip, postępując zgodnie z [oficjalną instrukcją instalacji](https://help.shodan.io/command-line-interface/0-installation).



x-cmd również udostępnia ten pakiet, a użytkownicy mogą skorzystać z oficjalnej wersji `shodan` w Pythonie, wywołując po prostu `x env use shodan` lub `x env try shodan`. x-cmd automatycznie przygotuje i będzie zarządzać wymaganym środowiskiem Pythona, więc użytkownicy nie muszą sami instalować Pythona.



### Cele i zalety tego modułu



Ten moduł to Shodan CLI zaimplementowany przy użyciu POSIX shell, awka i curl. Jest lekki (nie wymaga środowisk uruchomieniowych Pythona, Node i tym podobnych), przejrzysty i łatwy do rozszerzania.



Korzystając z bogatego ekosystemu modułów i pakietów w x-cmd, aktywnie staramy się integrować ten moduł z innymi, aby osiągnąć:


- Integrację ze źródłami danych z OSV, CVE, CPE, CWE i innymi.
- Generowanie bogatszych i bardziej interaktywnych raportów Shodana.
- Wykorzystanie możliwości analitycznych i automatyzacyjnych LLM, aby pomóc użytkownikom lepiej rozumieć dane Shodana.
- I więcej...

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan alert](/pl/mod/shodan/alert.md) | Zarządzanie alarmami |
| [x shodan dns](/pl/mod/shodan/dns.md) | Przeglądanie DNS |
| [x shodan entitydb](/pl/mod/shodan/entitydb.md) | Pobieranie informacji o spółkach notowanych w USA |
| [x shodan geo](/pl/mod/shodan/geo.md) | Wysyłanie pingów lub zapytań DNS z serwerów chmurowych w różnych regionach geograficznych. |
| [x shodan trend](/pl/mod/shodan/trend.md) | Shodan Trends przedstawia miesięczny podział historycznych wyników Shodan |
| [x shodan host](/pl/mod/shodan/host.md) | Przeglądanie i wyszukiwanie informacji o domenie |
| [x shodan notifier](/pl/mod/shodan/notifier.md) | Zarządzanie powiadomieniami |
| [x shodan httpheader](/pl/mod/shodan/httpheader.md) | Wyświetl informacje o nagłówkach żądań API Shodan |
| [x shodan info](/pl/mod/shodan/info.md) | Wyświetl informacje o wykorzystaniu kredytów API bieżącego konta |
| [x shodan internetdb](/pl/mod/shodan/internetdb.md) | Wyszukaj informacje o podanym adresie IP w bazie danych sieci Shodan |
| [x shodan ip](/pl/mod/shodan/ip.md) | Pobierz bieżący adres IP |
| [x shodan ping](/pl/mod/shodan/ping.md) | Wykonaj ping do hosta docelowego z wielu lokalizacji geograficznych |
| [x shodan open](/pl/mod/shodan/open.md) | Otwórz stronę internetową Shodan w przeglądarce i wyszukaj istotne informacje |
| [x shodan --](/pl/mod/shodan/--.md) | skrót dla `x shodan host search` |
| [x shodan count](/pl/mod/shodan/count.md) | skrót dla `x shodan host count` |
| [x shodan init](/pl/mod/shodan/init.md) | Zainicjuj konfigurację cfg |
| [x shodan profile](/pl/mod/shodan/profile.md) | Wyświetl stan bieżącego konta |
| [x shodan stream](/pl/mod/shodan/stream.md) | TODO |
| [x shodan scan](/pl/mod/shodan/scan.md) | Zarządzanie skanowaniem |
| [x shodan cve](/pl/mod/shodan/cve.md) | Sprawdź, czy do określonego produktu jest przypisana podatność |
| [x shodan cpe](/pl/mod/shodan/cpe.md) | Pobierz słownik CPE 2.3 na podstawie określonego produktu |
| [x shodan query](/pl/mod/shodan/query.md) | Wyszukiwanie z zapytaniem |
| [x shodan ddgo](/pl/mod/shodan/ddgo.md) | Wyszukuj informacje o oprogramowaniu na oficjalnej stronie shodan za pomocą DuckDuckGo |
| [x shodan ddai](/pl/mod/shodan/ddai.md) | Podsumuj listę treści o oprogramowaniu shodan za pomocą DuckDuckGo i modułu AI |
| [x shodan cfg](/pl/mod/shodan/cfg.md) | użyj cfg |
