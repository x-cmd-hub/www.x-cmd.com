---
url: /pl/mod/abox.md
---
# x abox

abox to narzędzie wiersza poleceń do zarządzania kontenerami Dockera z agentami AI.

Pozwala szybko uruchamiać, zatrzymywać i restartować kontenery,

a także wchodzić z nimi w interakcję przez tmux, ssh, exec itd.

Przydatny do lokalnego rozwoju i testowania agentów programowania AI (np. Claude Code, Codex, OpenCode).


::: tip Szybki start:
1. Uruchom kontener: `x abox start`
2. Połącz się z kontenerem i otwórz sesję tmux o nazwie claude: `x abox tmux :claude`
3. Zatrzymaj kontener: `x abox stop`
:::


## Przykłady

Uruchom domyślny kontener (bez SSH)

```sh
x abox start
```

Uruchom kontener z SSH (losowe hasło)

```sh
x abox start --pass - --port 2222
```

Uruchom nazwany kontener z kluczem SSH

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Usuń domyślny kontener

```sh
x abox rm
```

Wypisz wszystkie kontenery abox

```sh
x abox ls
```

Połącz się z domyślnym kontenerem przez tmux

```sh
x abox t
```

Uruchom w kontenerze sesję tmux o nazwie 'claude'

```sh
x abox tmux :claude
```

Zatrzymaj domyślny kontener

```sh
x abox stop
```

Wstrzymaj domyślny kontener

```sh
x abox pause
```

Wznów domyślny kontener

```sh
x abox resume
```

Uruchom interaktywny bash w domyślnym kontenerze

```sh
x abox cmdi bash
```

Wyczyść wszystkie kontenery i obrazy abox

```sh
x abox clearall
```

Upewnij się, że obraz abox istnieje (automatycznie przebuduj go, jeśli brakuje)

```sh
x abox prepare
```

Wymuś przebudowanie obrazu abox (bez pamięci podręcznej)

```sh
x abox rebuild
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x abox start](/pl/mod/abox/start.md) | Uruchom nowy kontener abox |
| [x abox stop](/pl/mod/abox/stop.md) | Zatrzymaj wskazany kontener abox |
| [x abox restart](/pl/mod/abox/restart.md) | Uruchom ponownie wskazany kontener abox |
| [x abox pause](/pl/mod/abox/pause.md) | Wstrzymaj wskazany kontener abox |
| [x abox resume](/pl/mod/abox/resume.md) | Wznów wskazany kontener abox |
| [x abox rm](/pl/mod/abox/rm.md) | Usuń wskazany kontener abox |
| [x abox ls](/pl/mod/abox/ls.md) | Wypisz wszystkie kontenery abox |
| [x abox fz](/pl/mod/abox/fz.md) | Interaktywny wybór kontenerów abox za pomocą FZF |
| [x abox tmux](/pl/mod/abox/tmux.md) | Połącz się z kontenerem przez tmux |
| [x abox cmd](/pl/mod/abox/cmd.md) | Wykonaj polecenie w kontenerze (nieinteraktywnie) |
| [x abox cmdi](/pl/mod/abox/cmdi.md) | Wykonaj polecenie w kontenerze (interaktywnie) |
| [x abox login](/pl/mod/abox/login.md) | Zaloguj się do kontenera (uruchom bash) |
| [x abox clearall](/pl/mod/abox/clearall.md) | Zatrzymaj i usuń wszystkie kontenery i obrazy abox |
| [x abox prepare](/pl/mod/abox/prepare.md) | Upewnij się, że obraz abox istnieje, i przebuduj go, jeśli brakuje |
| [x abox rebuild](/pl/mod/abox/rebuild.md) | Przebuduj obraz abox z bazy ubuntu, pomijając pamięć podręczną |
