---
url: /pl/mod/githook.md
---
# x githook

Zarządzanie Git Hooks
## Wprowadzenie



Używaj deklaratywnych plików konfiguracyjnych YAML do zarządzania Git Hooks swojego projektu.



Git Hooks: niestandardowe skrypty, które można zdefiniować tak, aby uruchamiały się podczas operacji Git — na przykład sprawdzania stylu kodu, lintowania danych i tym podobnych — przed zatwierdzeniem zmian.



Rozwijając moduł [gitconfig](/pl/mod/gitconfig.md), zauważyliśmy, że sposób zarządzania Git Hooks różni się w zależności od ekosystemu językowego. Na przykład Node.js ma Husky, Python ma pre-commit, a te narzędzia często opierają się na środowiskach uruchomieniowych poszczególnych języków i mają różne sposoby konfiguracji i użycia.



W tym kontekście wydzieliliśmy zarządzanie Git Hooks z modułu gitconfig i utworzyliśmy moduł githook. Moduł ten ma na celu zapewnienie bardziej uniwersalnego i wygodnego sposobu zarządzania Git Hooks — narzędzia gotowego do użycia, bez konieczności pobierania dodatkowych pakietów.



## Użycie


1. Utwórz deklaratywny plik konfiguracyjny `.x-cmd/git/hook.yml` w katalogu głównym projektu.
2. Opisz polecenia Git Hooks w pliku konfiguracyjnym. Na przykład:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. Uruchom polecenie, aby zastosować zmiany: `x githook apply`



## Automatyczne `apply` konfiguracji



Po pierwszym uruchomieniu `x githook apply` lub `x gitconfig apply` w projekcie każda zmiana konfiguracji hooków będzie automatycznie aktualizowana na podstawie czasów modyfikacji plików, zanim hook zostanie wywołany.



:::info

Ze względu na wydajność x-cmd nie jest ładowany w środowisku wykonywania hooków.



Jeśli chcesz używać `x` w środowisku hooka, możesz go załadować w następujący sposób:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## Konfiguracja po sklonowaniu repozytorium



Gdy klonujesz projekt za pomocą `x git clone`, `x gh cl`, `x gt cl` i innych poleceń CLI z serii git w x-cmd, zostanie wywołane `apply`, aby zastosować konfiguracje.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x githook apply](/pl/mod/githook/apply.md) | Zastosuj plik konfiguracji yml |
| [x githook clear](/pl/mod/githook/clear.md) | Usuń pliki hooks i anuluj konfigurację |
