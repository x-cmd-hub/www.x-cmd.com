---
url: /pl/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, nakładka na macOS sandbox-exec; użytkownicy mogą teraz używać `-0|-1|-3|-5|-9` do ustawiania podstawowych uprawnień oraz dodawania i usuwania uprawnień.

## Przykłady

Otwórz claudecode i zablokuj dostęp do: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

Zestaw reguł 9 domyślnie zezwala na wszystkie uprawnienia. Aby zablokować dostęp curl do internetu, należy podać --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Zestaw reguł 0 domyślnie odmawia wszystkich uprawnień. Aby uruchomić polecenie takie jak /bin/echo, należy podać --init oraz uprawnienie do uruchamiania pliku /bin/echo

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

Zestaw reguł 1 zapewnia domyślne uprawnienia do dostępu do systemowych folderów bin i uruchamiania podstawowych poleceń takich jak echo

```sh
x mac sb -1 /bin/echo hi
```

Zestaw reguł 3 zapewnia domyślne uprawnienia do uruchamiania nieinteraktywnych narzędzi wiersza poleceń takich jak ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

Zestaw reguł 3 zapewnia domyślne uprawnienia do uruchamiania nieinteraktywnych narzędzi wiersza poleceń takich jak ls, ale użytkownik nadal musi nadać uprawnienia do katalogu docelowego

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

Zestaw reguł 5 zapewnia domyślne uprawnienia do uruchamiania interaktywnych aplikacji CLI takich jak bash

```sh
x mac sb -5 bash
```

Zestaw reguł 5 zapewnia domyślne uprawnienia do uruchamiania aplikacji terminala takich jak `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Zabronić zapisu do /tmp. Polecenie `touch /tmp/test.txt` powinno się nie powieść.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Zezwól na dostęp do odczytu wskazanego pliku `/etc/hosts`. Polecenie `cat /etc/hosts` powinno się powieść.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Zabronić dostępu do systemu plików w `/tmp`. Polecenie `ls /tmp` powinno się nie powieść.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Użycie

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Zezwól na dostęp do wskazanego katalogu roboczego |
| `--wf`, `--workfile` |  | Zezwól na dostęp do wskazanego pliku roboczego |
| `--trace` |  | Zapisz informacje debugowania do wskazanego pliku |
| `-c`, `--code` |  | Dodaj własny kod reguły piaskownicy |
| `-q` |  | Szybko dodaj kod reguły piaskownicy (forma skrócona) |
| `-a` |  | Zezwól na operacje na pliku lub ścieżce. Format: `[rwx]:ścieżka`. `r` odczyt, `w` zapis, `x` uruchomienie. `p` plik lub podkatalog (domyślnie). Na przykład: `r:/ścieżka/do/pliku` (odczyt pliku), `w:/ścieżka/do/katalogu` (zapis w katalogu), `x:/bin/bash` (uruchomienie), `d:/tmp` (katalog i podkatalogi), `f:/etc/hosts` (konkretny plik) |
| `-d` |  | Zabronić operacji na pliku lub ścieżce. Format jak w -a |
| `-F` |  | Zabronić dostępu do systemu plików wskazanej ścieżki (x-denyfs) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--dryrun` | Tylko wyświetl wygenerowany profil piaskownicy, nie wykonuj polecenia |
| `--pp`, `--print-policy` | Wyświetl wygenerowaną politykę piaskownicy |
| `-9` | Domyślnie zezwalaj na wszystkie operacje (allow default); użytkownicy mogą ograniczać uprawnienia, aby zapobiec przypadkowym błędom lub chronić prywatność; w ten sposób można zbudować bezpieczną piaskownicę metodą czarnej listy |
| `-1` | Użyj zestawu reguł 1 (x-ruleset-1), który zapewnia dostęp do systemowych folderów bin i uruchamianie podstawowych poleceń |
| `-3` | Użyj zestawu reguł 3 (x-ruleset-3), który zapewnia uprawnienia do uruchamiania nieinteraktywnych narzędzi wiersza poleceń |
| `-5` | Użyj zestawu reguł 5 (x-ruleset-5), który zapewnia uprawnienia do uruchamiania interaktywnych aplikacji CLI |
| `-8` | Użyj zestawu reguł 8 (x-ruleset-8), który zapewnia dostęp do schowka |
| `--init` | Zezwól na operacje inicjalizacji (x-init) |
| `--all` | Zezwól na pełny dostęp do systemu plików (x-allow-rwx "/") |
| `--allrx` | Zezwól na uprawnienia do odczytu i uruchamiania (x-allow-allrx) |
| `--tty` | Zezwól na dostęp do TTY (x-allow-tty) |
| `--no-tty` | Zabronić dostępu do TTY (x-deny-tty) |
| `--homebin` | Zezwól na dostęp do katalogu bin w katalogu domowym użytkownika |
| `--sysbin` | Zezwól na dostęp do systemowego katalogu bin |
| `--home` | Zezwól na dostęp do katalogu domowego użytkownika |
| `--no-home` | Zabronić dostępu do katalogu domowego użytkownika |
| `--pwd` | Zezwól na dostęp do bieżącego katalogu roboczego |
| `--no-pwd` | Zabronić dostępu do bieżącego katalogu roboczego |
| `--ws` | Zezwól na dostęp do katalogu roboczego (najnowszy katalog z .x-cmd) |
| `--no-ws` | Zabronić dostępu do katalogu roboczego (najnowszy katalog z .x-cmd) |
| `--fork` | Zezwól na forkowanie procesów (x-allow-fork) |
| `--no-fork` | Zabronić forkowania procesów (x-deny-fork) |
| `--net` | Zezwól na dostęp do sieci (x-allow-net) |
| `--no-net` | Zabronić dostępu do sieci (x-deny-net) |
| `--e` | Zezwól na sprawdzanie istnienia plików (x-allow-file-existence-check) |
| `--no-e` | Zabronić sprawdzanie istnienia plików (x-deny-file-existence-check) |
| `--ioctl` | Zezwól na operacje ioctl (x-allow-ioctl) |
| `--no-ioctl` | Zabronić operacje ioctl (x-deny-ioctl) |
| `--pb` | Zezwól na dostęp do schowka (x-allow-pb) |
| `--no-pb` | Zabronić dostępu do schowka (x-deny-pb) |
| `--root` | Zezwól na dostęp do głównego systemu plików (x-allow-rwx "/") |
| `--no-root` | Zabronić dostępu do głównego systemu plików (x-denyfs "/") |
