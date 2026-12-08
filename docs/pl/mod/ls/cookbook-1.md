---
url: /pl/mod/ls/cookbook-1.md
---

# x ls - Przeglądanie zawartości katalogu lub archiwum

## Przeglądanie zawartości bieżącego katalogu

`x ls` udostępnia interaktywną aplikację, która pomaga szybko oglądać zawartość bieżącego katalogu lub wskazanej ścieżki — szczególnie przydatna w sytuacjach, gdy podczas diagnozowania często musisz sprawdzać zawartość katalogów.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/pl/image/mod/ls.1_1.webp)

![x ls (2)](/pl/image/mod/ls.1_2.webp)

W aplikacji interaktywnej:
- Użytkownicy mogą szybko przełączać się między katalogami za pomocą skrótów klawiszowych i oglądać pliki wraz z ich podstawowymi informacjami.
- Po wybraniu pliku lub katalogu i naciśnięciu Enter pojawia się menu skrótów z operacjami na następny krok, takimi jak zmiana katalogu czy usunięcie pliku.

## Przeglądanie zawartości katalogów z PATH

W niektórych sytuacjach może być potrzebne przejrzenie katalogów wprowadzanych przez zmienną środowiskową PATH w twoim systemie, aby przeanalizować konfigurację zmiennych środowiskowych lub sprawdzić, czy polecenia wykonują się poprawnie.

Uruchom poniższe polecenie, aby otworzyć interaktywną aplikację z katalogami wprowadzanymi przez zmienną PATH w twoim systemie i ich zawartością.

```sh
x ls :path
```

![x ls :path](/pl/image/mod/ls.1_3.webp)

## Przeglądanie zawartości archiwum

`x ls` ma też funkcję szybkiego wypisywania struktury plików archiwalnych bez rozpakowywania — przydatną, gdy musisz sprawdzić zawartość archiwum albo potwierdzić, czy plik skompresowany jest poprawny.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/pl/image/mod/ls.1_4.webp)

::: tip
Obsługuje popularne formaty archiwów, takie jak .zip i .tar.gz
:::

---
[Więcej] Aby dowiedzieć się więcej o module ls, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/ls
