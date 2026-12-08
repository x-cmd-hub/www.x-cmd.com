---
url: /pl/mod/retry/cookbook-2.md
---

# x retry – obsługiwane cele ponawiania

Ponieważ binarnie zaimplementowane polecenie retry potrafi ponawiać wyłącznie polecenia zewnętrzne i nie może ponawiać funkcji shella zdefiniowanych w bieżącym shellu, celem projektu modułu `x retry` jest zapewnienie obsługi funkcji shella.

Przy dłuższym korzystaniu pojawiają się jednak przypadki wymagające specjalnego podejścia. Oto najważniejsze:

## Ponawianie poleceń zdefiniowanych przez alias

Alias działa jak makro i wymaga rozwinięcia w momencie definicji, więc jego wykonanie zależy od funkcji `eval`.

Na przykład definiujemy alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "jakiś plik istnieje."'
```

Jeśli użyjesz bezpośrednio `x retry watch-some-file`, otrzymasz `command not found`.

W takiej sytuacji możesz użyć `x retry eval 'watch-some-file'`

Ogólnie rzecz biorąc, **zachowanie aliasów w niektórych shellowach posix bywa dość złożone, dlatego zalecamy korzystanie z funkcji, gdy tylko to możliwe**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "jakiś plik istnieje."; }
x retry watch_some_file
```

## Jak przekazywać zmienne środowiskowe

Na przykład, gdy wykonywane polecenie wymaga zmiennych środowiskowych

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**Metoda 1**: umieść zmienne środowiskowe przed `retry`

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**Metoda 2**: użyj `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

Rozważamy wprowadzenie Metody 3:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

Metoda 3 nie jest obecnie zaimplementowana, ponieważ nie znaleźliśmy jeszcze uzasadnionego przypadku użycia. Jeśli spotkasz scenariusz, który nie pasuje do Metody 1 ani Metody 2, [daj nam znać](https://x-cmd.com/start/community).

## Ponawianie funkcji zdefiniowanych w nushell (lub fish, pwsh, elvish itd.) w tym samym shellu

Na razie nie jest to obsługiwane, ponieważ w środowiskach shella nieposix x-cmd działa jako polecenie zewnętrzne, a funkcji zdefiniowanych w nushell nie można przekazać.

Podobnie jak w przypadku `x cd`, planujemy jednak w przyszłości udostępnić dedykowaną implementację umożliwiającą tę funkcję.
