---
url: /pl/mod/assert.md
---
# x assert

Narzędzie asercji testowych do weryfikacji wyników testów.



Zwraca kod wyjścia różny od zera w przypadku niepowodzenia.

Projekt: https://github.com/x-bash/assert


::: tip Najlepsze praktyki testowania:
1. Użyj 'x assert -- [ test ]' dla powodzenia polecenia
2. Użyj 'x assert ! cmd' dla oczekiwanych niepowodzeń
3. Cytuj zmienne: 'x assert === "$a" "$b"'
4. Neguj za pomocą ^: 'x assert is-file ^nonexist'
5. Wyciek zmiennych: 'x assert var save' → wywołaj funkcję → 'x assert var cmp'
:::


## Przykłady

Test: zweryfikuj, że polecenie zakończy się powodzeniem z kodem 0

```sh
x assert true [ 1 -eq 1 ]
```

Test: zweryfikuj, że polecenie zakończy się błędem z kodem różnym od 0

```sh
x assert ! false
```

Test: zignoruj stderr i zweryfikuj powodzenie polecenia

```sh
x assert exit-0 noisy_cmd
```

Test: wsadowo zweryfikuj, że wiele wartości to liczby całkowite

```sh
x assert is-int 1 2 3 4 5
```

Test: wsadowo zweryfikuj wiele liczb zmiennoprzecinkowych

```sh
x assert is-float 3.14 2.718 0.5
```

Test: wsadowo zweryfikuj wiele dodatnich liczb całkowitych (&gt;0)

```sh
x assert is-positive 42 100 999
```

Test: wsadowo zweryfikuj, że wiele zmiennych jest ustawionych

```sh
x assert is-set HOME PATH USER
```

Test: wsadowo zweryfikuj, że wiele zmiennych nie jest ustawionych (negacja ^)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

Test: zweryfikuj, że wiele wartości jest równych (3+)

```sh
x assert === "$a" "$b" "$c" "$d"
```

Test: zweryfikuj, że wartość należy do wielu kandydatów

```sh
x assert == "$status" pending running completed failed
```

Test: złożone wyrażenie regularne

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

Test: glob pasuje do jednego z wielu wzorców (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Test: wsadowo zweryfikuj istnienie wielu plików

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Test: wsadowo zweryfikuj istnienie wielu katalogów

```sh
x assert is-folder /tmp /var /home
```

Test: wsadowo zweryfikuj, że wiele plików nie istnieje (negacja ^)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

Test: zweryfikuj wyjście na stdout (heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

Test: zweryfikuj wyjście na stdout (potok)

```sh
echo expected | x assert stdout cat
```

Test: zweryfikuj wyjście na stderr

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

Test: zweryfikuj własny kod wyjścia

```sh
x assert return-42 mycmd
```

Test: zapisz migawkę zmiennych

```sh
x assert var save
```

Test: porównaj migawki (wykryj wyciek zmiennych)

```sh
x assert var cmp
```

Test: wykryj, czy funkcja przypadkiem nie zmienia zmiennych globalnych

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

Test: zezwól na nową zmienną my_func_result (+deklaracja)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

Test: zezwól na zmianę zmiennych count i status (:deklaracja)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

Test: zweryfikuj, że polecenie zakończy się określonym kodem wyjścia

```sh
x assert exit-42 false
```

Test: połącz wiele asercji w celu złożonej walidacji

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Użycie

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--`, `true` | Oczekuje powodzenia polecenia (kod powrotu 0). Przykład: x assert -- [ -f file ] |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x assert set-errexit](/pl/mod/assert/set-errexit.md) | Włącz tryb errexit: natychmiast zakończ skrypt przy niepowodzeniu asercji |
| [x assert unset-errexit](/pl/mod/assert/unset-errexit.md) | Wyłącz tryb errexit |
| [x assert var](/pl/mod/assert/var.md) | Migawka zmiennych: save zapisuje, cmp porównuje zmiany (+nowe/-usunięte/:zmienione), print wypisuje |
| [x assert is-nonempty](/pl/mod/assert/is-nonempty.md) | Oczekuje, że plik nie jest pusty (rozmiar &gt; 0) |
| [x assert is-int](/pl/mod/assert/is-int.md) | Oczekuje liczby całkowitej (liczb). Obsługuje wiele wartości |
| [x assert is-float](/pl/mod/assert/is-float.md) | Oczekuje liczby zmiennoprzecinkowej (liczb) |
| [x assert is-positive](/pl/mod/assert/is-positive.md) | Oczekuje dodatniej liczby całkowitej (&gt;0). Uwaga: 0 nie jest dodatnie |
| [x assert is-eq](/pl/mod/assert/is-eq.md) | Oczekuje, że dwie wartości są równe |
| [x assert is-set](/pl/mod/assert/is-set.md) | Oczekuje, że zmienna jest ustawiona. Użyj ^var, aby sprawdzić nieustawioną |
| [x assert is-exsited](/pl/mod/assert/is-exsited.md) | Oczekuje, że plik/katalog istnieje |
| [x assert is-file](/pl/mod/assert/is-file.md) | Oczekuje zwykłego pliku |
| [x assert is-folder](/pl/mod/assert/is-folder.md) | Oczekuje katalog |
| [x assert is-pipe](/pl/mod/assert/is-pipe.md) | Oczekuje nazwanej rury (FIFO) |
| [x assert is-socket](/pl/mod/assert/is-socket.md) | Oczekuje pliku gniazda (socket) |
| [x assert is-link](/pl/mod/assert/is-link.md) | Oczekuje dowiązania symbolicznego |
| [x assert is-readable](/pl/mod/assert/is-readable.md) | Oczekuje, że plik jest do odczytu |
| [x assert is-writable](/pl/mod/assert/is-writable.md) | Oczekuje, że plik jest zapisywalny |
| [x assert is-executable](/pl/mod/assert/is-executable.md) | Oczekuje, że plik jest wykonywalny |
| [x assert ===](/pl/mod/assert/===.md) | Oczekuje, że wszystkie wartości są równe |
| [x assert ==](/pl/mod/assert/==.md) | Oczekuje, że pierwsza wartość pasuje do jednej z listy |
| [x assert =-](/pl/mod/assert/=-.md) | Oczekuje, że wartość pasuje do wzorca case (glob) |
| [x assert ==-](/pl/mod/assert/==-.md) | Oczekuje, że wartość znajduje się wśród podanych wartości (bez rozróżniania wielkości liter) |
| [x assert stdout](/pl/mod/assert/stdout.md) | Oczekuje, że stdout jest równy treści ze stdin (styl heredoc) |
| [x assert stderr](/pl/mod/assert/stderr.md) | Oczekuje, że stderr jest równy treści ze stdin |
| [x assert ypart](/pl/mod/assert/ypart.md) | Oczekuje, że zawartość yml zawiera lub jest równa oczekiwanej |
