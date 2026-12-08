---
url: /pl/start/linux.md
---

# Linux i macOS

🎯 Ten dokument opisuje, jak zainstalować `x-cmd` w systemach `MacOS` oraz dystrybucjach Linux takich jak `Ubuntu`, `Debian`, `Fedora` i `Alpine`.

Po udanej instalacji zapraszamy do lektury [Przewodnika szybkiego startu](/pl/start/get-started.md) ~ Ten przewodnik pomoże Ci szybko opanować podstawowe możliwości x-cmd, takie jak autouzupełnianie, dostosowywanie motywów, zarządzanie modułami i zarządzanie pakietami.

## Instalacja w POSIX Shell

Jeśli używasz shella zgodnego z POSIX (takiego jak `bash`, `zsh`, `ash`, `dash`), możesz bezpośrednio wykonać poniższe polecenia, aby zakończyć instalację.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Instalacja w shellowie nieposixowym

### Zalecane rozwiązanie

Zalecamy zainstalowanie x-cmd w shellu systemowym (np. bash), a następnie aktywowanie obsługi dla docelowego shella nieposixowego:

```bash
# Najpierw zainstaluj x-cmd
eval "$(curl https://get.x-cmd.com)"

# Aktywuj obsługę fish
x fish --setup

# Otwórz ponownie fish, aby wczytać pliki rc
fish
```

### Instalacja bezpośrednio w shellowie nieposixowym

```bash
## Zainstaluj x-cmd
curl https://get.x-cmd.com | sh -i

## Aktywuj obsługę x-cmd dla shella fish
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Pokrewne dokumentacje tematyczne o shellach

- [fish](/pl/start/fish.md)
- [elvish](/pl/start/elvish.md)
- [nushell](/pl/start/nushell.md)
- [xonsh](/pl/start/xonsh.md)
- [tcsh](/pl/start/tcsh.md)

## Instalacja w środowisku kontenera Linux

W przypadku `CentOS`, `Fedora` oraz dystrybucji Linux z preinstalowanymi `curl` lub `wget` możesz od razu skorzystać z metod opisanych powyżej.

### Postępowanie w minimalistycznych środowiskach kontenerowych

Niektóre minimalistyczne kontenery Linux mogą nie mieć potrzebnych narzędzi:

- Kontenery oparte na `Debian` (np. `Debian`, `Ubuntu`) domyślnie zwykle nie zawierają `wget` ani `curl`
- Kontenery `Alpine` mają wbudowany `wget`, ale starsze wersje mogą nie obsługiwać `https`

Dlatego udostępniamy metodę instalacji opartą na `docker cp`:

```bash
# Metoda 1: Uruchom nowy kontener i zainstaluj x-cmd
x docker run -x -it <container name or id>

# Metoda 2: Zainstaluj x-cmd dla istniejącego kontenera
x docker setup <container name or id>
```

- Dokumentacja: [moduł docker](/pl/mod/docker.md)

## Instalacja przez SSH

:::warning
TODO: Do uzupełnienia
:::
