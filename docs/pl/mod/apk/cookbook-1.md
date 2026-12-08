---
url: /pl/mod/apk/cookbook-1.md
---

# x apk - Rozszerzenie menedżera pakietów Alpine Linux

Alpine Linux ceni się za lekki i bezpieczny projekt, a `apk` jako jego oficjalny menedżer pakietów jest równie zwięzły i wydajny. Czasem jednak chcemy wygodniejszej obsługi, łatwiejszego przełączania mirrorów i bardziej wyprzedzającej ochrony. `x apk` powstało właśnie po to — nakłada na natywny `apk` zupełnie nowy sposób pracy.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## Interaktywne przeglądanie: szukaj pakietów jak w sklepie z aplikacjami

Zapomnij o zapamiętywaniu dokładnych nazw pakietów! Wystarczy uruchomić `x apk`, a znajdziesz się w interaktywnym interfejsie przeglądania pakietów (domyślnie z użyciem potężnego narzędzia `fzf`). Możesz w nim:

*   **Wyszukiwanie rozmyte:** wpisujesz słowa kluczowe w czasie rzeczywistym, a lista pakietów filtruje się dynamicznie.
*   **Podgląd na żywo:** wybierasz pakiet, a szczegółowe informacje pojawiają się natychmiast w panelu po prawej.
*   **Wygodne akcje:** po wybraniu pakietu możesz od razu zdecydować, czy go zainstalować, czy obejrzeć szczegóły.

> Jeśli nie masz zainstalowanego `fzf`, to `x-cmd` automatycznie pobierze i uruchomi `fzf` przy wykonaniu `x apk` — nie trzeba nic instalować ręcznie.

```sh
x apk
```

![x apk](/pl/image/mod/apk.1_1.webp)

Takie interaktywne podejście znacząco obniża barierę wyszukiwania i instalowania pakietów, co jest szczególnie przydatne, gdy nie pamiętasz dokładnej nazwy.

## Zmiana mirrora jednym kliknięciem: pożegnij się z wolnymi pobieraniami

W niektórych sieciach połączenie bezpośrednio z oficjalnymi źródłami Alpine bywa wolne. `x apk` wygodnie integruje zarządzanie mirrorami, dzięki czemu łatwo przejdziesz na szybsze mirrory.

Chcesz zobaczyć, które mirrory są zalecane?

```sh
x apk mirror ls
```

Po wykonaniu tego polecenia zobaczysz listę podobną do poniższej, zawierającą oficjalne źródło oraz często używane mirrory, takie jak Alibaba Cloud, Huawei Cloud czy Tsinghua University.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

Gdy znajdziesz preferowany mirror (na przykład `tuna` z Tsinghua), przełączenie kończy się jednym poleceniem:

```sh
x apk mirror set tuna
```

`x apk` automatycznie tworzy kopię zapasową Twojej pierwotnej konfiguracji, modyfikuje plik `/etc/apk/repositories` i uruchamia `apk update`, aby odświeżyć indeks. Od teraz możesz cieszyć się błyskawicznie szybkim pobieraniem! Aby wrócić do oficjalnego źródła, użyj `x apk mirror unset`.

## Skanowanie bezpieczeństwa: wyprzedzająca obrona, która zapobiega problemom

Bezpieczeństwo łańcucha dostaw oprogramowania ma coraz większe znaczenie. Czy w zainstalowanych pakietach są znane podatności? `x apk` integruje `osv-scanner`, więc możesz wygodnie skanować zainstalowane pakiety i ich zależności pod kątem luk bezpieczeństwa.

```sh
x apk osv
```

To polecenie analizuje plik `/lib/apk/db/installed` i przekazuje listę zainstalowanych pakietów do OSV-Scanner do wykrywania. Po skanowaniu raportuje znalezione potencjalne podatności, pomagając ocenić ryzyko i na czas podjąć odpowiednie działania (na przykład zaktualizować pakiety). To kluczowy krok w utrzymaniu bezpieczeństwa systemu.

::: tip
`x apk` mocno poprawia wrażenia z pracy z natywnym `apk` dzięki interaktywnemu interfejsowi, wygodnemu zarządzaniu mirrorami i wbudowanemu skanowaniu bezpieczeństwa. Niezależnie od tego, czy dopiero zaczynasz z Alpine, czy używasz go od lat, `x apk` pomoże Ci sprawniej i bezpieczniej zarządzać pakietami. Spróbuj!
:::
