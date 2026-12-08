---
url: /pl/mod/zuz/cookbook-1.md
---

# x zuz (1) - Narzędzie do kompresji i rozpakowywania w wielu formatach

## Pakowanie plików i katalogów do archiwów

W codziennym użyciu często trzeba spakować pliki lub katalogi do archiwów. Różne formaty kompresji wymagają jednak różnych narzędzi, a sposób wywoływania tych narzędzi często bywa niespójny.

Dlatego `x-cmd` zaprojektował moduł `x zuz`. Jest to narzędzie do kompresji i rozpakowywania w wielu formatach, działające na różnych platformach, stworzone po to, żeby użytkownicy nie musieli pamiętać różnych poleceń dla każdego formatu kompresji — wystarczy jedno proste polecenie, aby z łatwością wykonać wszystkie zadania.

`x z` to skrót od polecenia `x zuz compress`, które służy do pakowania wskazanych plików lub katalogów i tworzenia archiwów w wskazanym formacie.

::: tip
Do kompresji używaj polecenia `x z`
:::

- Na przykład skompresuj plik `setup.log` do formatu `zip`:

    ```sh
    x z log.zip setup.log
    ```

- Na przykład spakuj razem plik `setup.log` i katalog `bin/` do formatu `tar.gz`:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [image] Wyjście polecenia x z podczas pakowania archiwów zip i tar.gz -->
![x z](/pl/image/mod/zuz.1_1.webp)

Niezależnie od tego, czy chodzi o jeden plik, czy o wiele plików i katalogów, polecenie `x z` automatycznie wykona za Ciebie odpowiednie zadanie kompresji — nie musisz się martwić, którego narzędzia kompresującego ani jakich opcji użyć. Wystarczy wskazać docelowy format kompresji oraz pliki lub katalogi źródłowe.

## Podgląd obsługiwanych formatów archiwów

Moduł `x zuz` obsługuje wiele formatów kompresji, pokrywając typowe potrzeby kompresji i rozpakowywania. Aktualnie obsługiwane formaty kompresji i rozpakowywania możesz zobaczyć poleceniem:

```sh
x zuz show
```

<!-- [image] Wyjście polecenia x zuz show -->
![x zuz show](/pl/image/mod/zuz.1_2.webp)

:::: ul
::: li **Obsługiwane formaty kompresji**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **Obsługiwane formaty rozpakowywania**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## Wypisywanie zawartości archiwum bez rozpakowywania

Aby wygodnie sprawdzić zawartość archiwum, zweryfikować integralność plików lub szybko odnaleźć konkretny plik, moduł `x zuz` pozwala wypisać pliki wewnątrz archiwum bez rozpakowywania całego pakietu.

Na przykład wypisz pliki w archiwach `log.zip` i `example.tar.gz`:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [image] Wyjście polecenia x zuz ls -->
![x zuz ls](/pl/image/mod/zuz.1_3.webp)

---
[Więcej] Aby dowiedzieć się więcej o module zuz, odwiedź x-cmd.com/mod/zuz

