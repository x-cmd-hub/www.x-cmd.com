---
url: /pl/mod/termux/proot-distro.md
---
# x termux proot-distro

Menedżer dystrybucji Linuksa oparty na PRoot dla Termux, umożliwiający łatwą instalację i uruchamianie dystrybucji takich jak Ubuntu i Debian.

## Przykłady

Wypisz obsługiwane dystrybucje

```sh
x termux pd ls
```

Zainstaluj dystrybucję Ubuntu

```sh
x termux pd install ubuntu
```

Uruchom dystrybucję Ubuntu

```sh
x termux pd run ubuntu
```

Zaloguj się do dystrybucji Ubuntu

```sh
x termux pd login ubuntu
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | Stworzymy nową bazę kodu dla proot-distro, czyli zmodyfikowaną wersję oryginalnego termux-proot-distro.

Używamy aria2 zamiast curl, aby zapewnić możliwość wznawiania pobierania (z limitem równoległości wynoszącym 2). Dla użytkowników z Chin kontynentalnych niektóre adresy GitHub będą automatycznie konwertowane na adresy Codeberg.

Dzięki temu użytkownicy nie muszą ręcznie ustawiać źródła lustra poleceniem mirror.

Ponieważ proot-distro sprawdza sumę kontrolną obrazu w celu zapewnienia bezpieczeństwa, pobieranie zostanie odpowiednio przekierowane.

To polecenie jest wciąż na etapie eksperymentalnym. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | Zainstaluj wskazaną dystrybucję. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | Uruchom polecenie we wskazanej dystrybucji. Podobnie jak `x termux pg login`, ale automatycznie pobierze i zainstaluje dystrybucję.

Później zostaną dodane kolejne funkcje w stylu docker run.

Podobnie jak w przypadku login, utworzenie kontenera proot zajmuje chwilę, a jeśli urządzenie z Androidem ma optymalizację energii dla aplikacji Termux, może to powodować wahania czasu tworzenia (na moim urządzeniu waha się od 2 s do 10 s, ale stabilizuje się na 2 s przy wyłączonej optymalizacji energii). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | Przygotuj środowisko uruchomieniowe proot-distro, zwykle nie trzeba go wywoływać ręcznie.

Implementacja polega na instalacji proot i proot-distro przez pkg, a podpolecenie run automatycznie ją wywoła w razie potrzeby. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | Wyświetl tę informację pomocy. |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | Utwórz kopię zapasową wskazanej dystrybucji. |
| [x termux proot-distro list](#x-termux-proot-distro-list) | Wypisz obsługiwane dystrybucje i ich stan instalacji. |
| [x termux proot-distro login](#x-termux-proot-distro-login) | Uruchom powłokę logowania dla wskazanej dystrybucji. |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | Usuń wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | Zmień nazwę zainstalowanej dystrybucji. |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | Zainstaluj od zera wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | Przywróć wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | Wyczyść pamięć podręczną pobranych plików. |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | Kopiuj pliki z dystrybucji/do niej. |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | Wypisuje katalog przechowujący katalog główny dystrybucji. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | Wejdź do katalogu głównego wskazanej dystrybucji. |


### x termux proot-distro cnpatch

Stworzymy nową bazę kodu dla proot-distro, czyli zmodyfikowaną wersję oryginalnego termux-proot-distro.

Używamy aria2 zamiast curl, aby zapewnić możliwość wznawiania pobierania (z limitem równoległości wynoszącym 2). Dla użytkowników z Chin kontynentalnych niektóre adresy GitHub będą automatycznie konwertowane na adresy Codeberg.

Dzięki temu użytkownicy nie muszą ręcznie ustawiać źródła lustra poleceniem mirror.

Ponieważ proot-distro sprawdza sumę kontrolną obrazu w celu zapewnienia bezpieczeństwa, pobieranie zostanie odpowiednio przekierowane.

To polecenie jest wciąż na etapie eksperymentalnym.


- **Użycie**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

Zainstaluj wskazaną dystrybucję.


- **Użycie**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

Uruchom polecenie we wskazanej dystrybucji. Podobnie jak `x termux pg login`, ale automatycznie pobierze i zainstaluje dystrybucję.

Później zostaną dodane kolejne funkcje w stylu docker run.

Podobnie jak w przypadku login, utworzenie kontenera proot zajmuje chwilę, a jeśli urządzenie z Androidem ma optymalizację energii dla aplikacji Termux, może to powodować wahania czasu tworzenia (na moim urządzeniu waha się od 2 s do 10 s, ale stabilizuje się na 2 s przy wyłączonej optymalizacji energii).


- **Przykłady**:

Uruchom ls /bin w dystrybucji Debian

```sh
x termux pd run debian ls /bin
```

Uruchom sh w dystrybucji Alpine

```sh
x termux pd run alpine sh
```

- **Użycie**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

Przygotuj środowisko uruchomieniowe proot-distro, zwykle nie trzeba go wywoływać ręcznie.

Implementacja polega na instalacji proot i proot-distro przez pkg, a podpolecenie run automatycznie ją wywoła w razie potrzeby.


- **Użycie**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

Wyświetl tę informację pomocy.


- **Użycie**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

Utwórz kopię zapasową wskazanej dystrybucji.


- **Użycie**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

Wypisz obsługiwane dystrybucje i ich stan instalacji.


- **Użycie**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

Uruchom powłokę logowania dla wskazanej dystrybucji.


- **Użycie**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

Usuń wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane!


- **Użycie**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

Zmień nazwę zainstalowanej dystrybucji.


- **Użycie**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

Zainstaluj od zera wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane!


- **Użycie**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

Przywróć wskazaną dystrybucję. OSTRZEŻENIE: to polecenie niszczy dane!


- **Użycie**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

Wyczyść pamięć podręczną pobranych plików.


- **Użycie**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

Kopiuj pliki z dystrybucji/do niej.


- **Użycie**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

Wypisuje katalog przechowujący katalog główny dystrybucji.


- **Użycie**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

Wejdź do katalogu głównego wskazanej dystrybucji.


- **Użycie**:

```sh
x termux proot-distro|pd cd
```