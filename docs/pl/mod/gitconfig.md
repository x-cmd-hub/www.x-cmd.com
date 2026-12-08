---
url: /pl/mod/gitconfig.md
---
# x gitconfig

Zarządzanie konfiguracją Git
## Wprowadzenie



Zarządzaj konfiguracją Git projektu za pomocą deklaratywnych plików YAML — gotowe rozwiązanie do zarządzania plikiem `.git/config` projektu.



## Użycie


1. Utwórz deklaratywny plik konfiguracyjny `.x-cmd/git/config.yml` w katalogu głównym projektu.
2. Opisz konfigurację Gita. Mamy do dyspozycji dwie metody zapisu konfiguracji, oto przykłady:
```yml
# 1. Użyj `.` dla relacji hierarchicznych.
core.editor: vim
# 2. Użyj obiektów zagnieżdżonych.
core:
  editor: vim
```
3. Uruchom polecenie, aby zastosować zmiany: `x gitconfig apply`



## Połączenie z modułem motywu w celu powiadamiania o zmianach



Moduł [theme](/pl/mod/theme.md) porównuje czasy modyfikacji plików konfiguracyjnych w katalogu projektu. Wstawia powiadomienia o zmianach w wierszu poleceń, sugerując użytkownikowi zastosowanie konfiguracji, gdy jest to potrzebne.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Konfiguracja po sklonowaniu repozytorium



Gdy klonujesz projekt za pomocą `x git clone`, `x gh cl`, `x gt cl` i innych poleceń CLI z serii git w x-cmd, zostanie wywołane `apply`, aby zastosować konfiguracje.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gitconfig apply](/pl/mod/gitconfig/apply.md) | zastosuj yml konfiguracji gita |
