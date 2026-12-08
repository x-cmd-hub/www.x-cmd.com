---
url: /pl/mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - Pobieranie lokalnego adresu IP i informacji o sieci

## Pobieranie lokalnych i publicznych adresów IP

Różne systemy operacyjne używają różnych poleceń, aby uzyskać informacje o lokalnym adresie IP, a w niektórych przypadkach trzeba nawet doinstalować dodatkowe narzędzia za pomocą menedżerów pakietów.

Aby uprościć ten proces, `x-cmd` udostępnia polecenie `x ip`, które daje użytkownikom spójne doświadczenie niezależnie od systemu operacyjnego.

::::ul
::: li Uruchom `x ip`

```sh
x ip
```

:::
::: li ![x ip](/pl/image/mod/ip.1_1.webp)
:::
::::

Po uruchomieniu tego polecenia automatycznie wykrywany i wyświetlany jest bieżący lokalny adres IP sieci oraz publiczny adres IP — szybki podgląd i potwierdzenie stanu sieci.

::: tip
To polecenie automatycznie wykrywa bieżące środowisko sieciowe, bez ręcznej konfiguracji i bez instalowania dodatkowych narzędzi.
:::

## Pobieranie lokalizacji geograficznej publicznego IP

`x ip` pozwala pobrać położenie geograficzne wskazanego adresu IP za pośrednictwem usługi `ipinfo.io`.

Uruchomienie poniższego polecenia wyświetli dane o lokalizacji geograficznej publicznego IP Twojej maszyny, na przykład kraj, miasto i inne.

::::ul
::: li Lokalizacja Twojego publicznego IP

```sh
x ip geolite
```

:::
::::

Ponadto możesz sprawdzić informacje o położeniu dowolnego innego adresu IP, aby przeanalizować geograficzne rozmieszczenie połączeń sieciowych.

::::ul
::: li Lokalizacja konkretnego IP

```sh
x ip geolite 8.8.8.8
x ip geolite 185.199.108.153
```

:::
::::

::: tip
Do testowania usługi wyszukiwania lokalizacji można użyć także typowych adresów publicznych serwerów DNS, takich jak `8.8.8.8` firmy Google czy `185.199.108.153` serwisu GitHub.
:::

## Lista aktywnych hostów w tej samej sieci

`x ip` udostępnia prostą funkcję skanowania IP, która pomaga szybko wykryć aktywne hosty w tej samej sieci lokalnej.

Na przykład uruchomienie poniższego polecenia przeskanuje wszystkie aktywne hosty w podsieci `192.168.89.0/24` i wyświetli ich adresy IP, co przydaje się do odnajdywania urządzeń i diagnozowania problemów w sieci lokalnej.

::::ul
::: li Przeskanuj aktywne hosty w sieci LAN

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/pl/image/mod/ip.1_2.webp)
:::
::::

::: tip
Funkcja skanowania sieci lokalnej sprawdza się w typowych podsieciach `/24`. Aby skanować inne sieci, dostosuj parametry do swojej konfiguracji sieciowej.
:::

---
[Więcej] Aby dowiedzieć się więcej o module ip, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/ip
