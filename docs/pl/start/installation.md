---
url: /pl/start/installation.md
---

# Przewodnik instalacji

Ten przewodnik opisuje, jak zainstalować, zaktualizować i odinstalować x-cmd w różnych środowiskach shella i systemach operacyjnych.

x-cmd to biblioteka i zestaw narzędzi wiersza poleceń napisany w składni zgodnej z POSIX Shell, zaprojektowany tak, by elastyczność i lekkość działania były nadrzędne. Aby ograniczyć wpływ na system, rdzeń x-cmd zależy wyłącznie od preinstalowanych poleceń systemowych i działa jedynie w katalogu użytkownika, więc instalacja i większość zastosowań nie wymagają uprawnień root.

Między systemami i shellami występują różnice. Dzięki informacjom zwrotnym i wsparciu użytkowników x-cmd dostarcza rozwiązania dla tych różnic.

Po udanej instalacji zapraszamy do lektury [Przewodnika szybkiego startu](/pl/start/get-started.md) ~ Ten przewodnik pomoże Ci szybko opanować podstawowe możliwości x-cmd, takie jak autouzupełnianie, dostosowywanie motywów, zarządzanie modułami i zarządzanie pakietami.

## Instalacja skryptem dla POSIX Shell

Najwygodniejszą metodą instalacji jest użycie oficjalnego skryptu instalacyjnego x-cmd, dostępnego pod adresem [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html).

Ten skrypt jest napisany w składni zgodnej z POSIX Shell. Użytkownicy mogą go pobrać poleceniem `curl` lub `wget` i uruchomić bezpośrednio w **bash, zsh, dash, ash**.

::::ul
:::li Instalacja poleceniem `curl`
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Instalacja poleceniem `wget`
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="instalacja poleceniem curl,instalacja poleceniem wget"
   size="large"
/>

## Instalacja w Fish, Elvish, Nushell, Xonsh, Tcsh

Ponieważ skrypt instalacyjny używa składni shella POSIX, nie może działać bezpośrednio w środowiskach nieposixowych. Użyj następujących poleceń:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

Po instalacji, aby x-cmd ładował się automatycznie przy starcie shella, użyj polecenia `x <shell-name> --setup`:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Dokumentacja tematyczna:
- [fish](/pl/start/fish.md)
- [elvish](/pl/start/elvish.md)
- [nushell](/pl/start/nushell.md)
- [xonsh](/pl/start/xonsh.md)
- [tcsh](/pl/start/tcsh.md)

## Instalacja w Windows i PowerShell

Udostępniamy do pobrania skrypt wsadowy [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat), który uruchamia instalację po podwójnym kliknięciu.

Możesz też wywołać go z PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Szczegółowa dokumentacja: [Instalacja w Windows](/pl/start/windows.md), [temat PowerShell](/pl/start/powershell.md)

## Instalacja przez systemowego menedżera pakietów

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd jest oficjalną częścią [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) — opiekunowie Homebrewa dostarczają gotowe bottle dla macOS i Linux, więc nie trzeba nic kompilować lokalnie.

::::ol
:::li Uruchom polecenie instalacji
```sh
brew install x-cmd
```
:::
:::li Po udanej instalacji aktywuj w środowisku bieżącego użytkownika <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd zgłosił chęć wejścia do oficjalnych repozytoriów Debiana przez [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). Specjalne podziękowania dla [Benj. Mako Hill](https://mako.cc/) (dewelopera Debiana) za poświęcony czas na recenzję i wskazówki.

Wniosek jest w trakcie realizacji; obecny stan:

1. Zbudowanie zgodnego z polityką pakietu `.deb` i umieszczenie go w miejscu dostępnym dla recenzentów. Ten krok jest gotowy; artefakty znajdziesz w [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Postawienie oficjalnego repozytorium APT z podpisami GPG i metadanymi `Release`. Szkielet [`x-cmd/deb`](https://github.com/x-cmd/deb) już istnieje; trwa dodawanie podpisywania GPG.

Jeśli znasz proces pakowania w Debianie, możesz pomóc w recenzji, testowaniu albo w rekomendacji Sponsora — wystarczy odpowiedź w [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Dziękujemy każdemu deweloperowi, który pomaga x-cmd trafić do głównych dystrybucji.**

Szczegóły dotyczące używania i pakowania pakietu deb x-cmd znajdziesz na [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Oficjalne repozytorium APT (zalecane)

x-cmd udostępnia oficjalne repozytorium APT pod adresem [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). Pakiet jest niezależny od architektury (`Architecture: all`) i automatycznie obejmuje amd64, arm64, armhf oraz i386:

::::ol
:::li Dodaj repozytorium
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Zaktualizuj i zainstaluj
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Bezpośrednie pobranie .deb

Gdy dodanie repozytorium jest niewygodne, pobierz `.deb` z GitHub Releases:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

Po udanej instalacji aktywuj:

```sh
x-cmd
```

### RPM (Fedora)

x-cmd zgłosił chęć wejścia do oficjalnych repozytoriów Fedory przez [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). Specjalne podziękowania dla Artura Frenszek-Iwickiego (packagera Fedory) za poświęcony czas na recenzję i wskazówki.

Wniosek jest w trakcie realizacji; obecny stan:

1. Zbudowanie zgodnego z polityką pakietu `.rpm`, z kilkoma rundami recenzji. Najnowsza wersja przekazana do przeglądu to v0.10.10.

2. Przed oficjalną akceptacją bieżące kompilacje są dostępne w oficjalnym repozytorium COPR Fedory: [`x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd), obejmującym Fedora 44 / CentOS Stream 10 / Fedora rawhide.

Jeśli znasz pakowanie w Fedorze, możesz pomóc w recenzji albo zarekomendować Sponsora — odpowiedz w [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Dziękujemy każdemu deweloperowi, który pomaga x-cmd trafić do głównych dystrybucji.**

Szczegóły dotyczące używania i pakowania pakietu RPM x-cmd znajdziesz na [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Instalacja przez COPR (zalecana)

COPR to oficjalna usługa Fedory do budowania i dystrybucji pakietów firm trzecich, podpisywana automatycznie przez infrastrukturę Fedory, bez dodatkowej konfiguracji zaufania:

::::ol
:::li Włącz repozytorium COPR
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li Zainstaluj x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

Po udanej instalacji aktywuj:

```sh
x-cmd
```


### APK (Alpine)

x-cmd zgłosił chęć wejścia do oficjalnych repozytoriów Alpine przez [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). Specjalne podziękowania dla [@qaqland](https://gitlab.alpinelinux.org/qaqland) i [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) za poświęcony czas na recenzję i wskazówki.

Wniosek jest w trakcie realizacji; obecny stan:

1. Zbudowanie zgodnego z polityką pliku `APKBUILD` i przejście kontroli CI.

2. Postawienie oficjalnego repozytorium apk z podpisami GPG. Szkielet [`x-cmd/apk`](https://github.com/x-cmd/apk) już istnieje; trwa dodawanie podpisywania.

Jeśli znasz pakowanie w Alpine, możesz pomóc w recenzji albo zarekomendować Sponsora — odpowiedz w [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Dziękujemy każdemu deweloperowi, który pomaga x-cmd trafić do głównych dystrybucji.**

#### Oficjalne repozytorium apk (zalecane)

x-cmd udostępnia oficjalne repozytorium apk pod adresem [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), z jednym pakietem niezależnym od architektury:

::::ol
:::li Dodaj repozytorium
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Zaktualizuj i zainstaluj
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
Repozytorium nie jest jeszcze podpisane GPG, więc instalacja wymaga `--allow-untrusted`; tę opcję można usunąć po włączeniu podpisywania.
:::

Po udanej instalacji aktywuj:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd jest obecnie publikowany w [AUR](https://aur.archlinux.org/packages/x-cmd), utrzymywany bezpośrednio przez zespół x-cmd. Długoterminowym celem jest wejście do oficjalnych repozytoriów Arch (z możliwością instalacji przez `pacman`), co wymaga Trusted User albo Developera gotowego zostać sponsorem.

Obecny stan:

1. Pakiet AUR jest aktywnie utrzymywany i zsynchronizowany z wydaniami x-cmd.

2. Sygnał społeczności Arch o tym, czy pakiet AUR jest dojrzały na tyle, by awansować do oficjalnych repozytoriów, sprowadza się do dwóch rzeczy: liczby głosów w AUR (zwykle 10+ głosów zaczyna przyciągać uwagę TU/Dev) i gotowości TU/Dev do sponsorowania. Żadne z tych zadań nie wymaga pisania recenzji — oba można wykonać od ręki.

Jeśli zainstalowałeś x-cmd, możesz oddać Vote na [stronie AUR](https://aur.archlinux.org/packages/x-cmd); jeśli znasz jakiegoś Arch TU albo Developera, rozważ polecenie x-cmd. **Dziękujemy każdemu deweloperowi, który pomaga x-cmd trafić do głównych dystrybucji.**

::::ol
:::li Uruchom polecenie instalacji
```sh
sudo yay -S x-cmd
# or
sudo paru -S x-cmd
```
:::
:::li Po udanej instalacji aktywuj w środowisku bieżącego użytkownika <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Inne metody instalacji

::::ul
:::li Kontener Docker
W minimalistycznych środowiskach kontenerowych Linux bez preinstalowanych `curl` lub `wget` możesz użyć:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Dokumentacja: [dokumentacja modułu Docker](/pl/mod/docker.md)
:::

:::li Instalacja zdalna przez SSH
Prześlij pakiet instalacyjny x-cmd all-in-one do katalogu użytkownika zdalnego serwera przez scp i uruchom rozpakowywanie oraz automatyczną konfigurację.

- Dokumentacja: [instalacja air-gap](/pl/start/airgap.md)
:::
::::

## Inni systemowi menedżerowie pakietów

| Menedżer pakietów | Status | Śledzenie |
|---------|------|------|
| apt | W przeglądzie | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | W przeglądzie | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | W przeglądzie | [Arch AUR page](https://aur.archlinux.org/packages/x-cmd) |
| dnf | W przeglądzie | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## Najczęściej zadawane pytania

### P: Jak zaktualizować x-cmd?

Uruchom `x upgrade`:

```bash
x upgrade
```

Albo uruchom ponownie skrypt instalacyjny:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Proces aktualizacji nie usuwa starszych wersji x-cmd ani nie wpływa na inne otwarte środowiska shella. Zobacz [dokumentację aktualizacji](/pl/start/upgrade.md).


### P: Jak odinstalować x-cmd?
Uruchom:

```bash
x uninstall self
```

Usuwa to katalog `~/.x-cmd.root` i czyści polecenia ładujące x-cmd z plików konfiguracyjnych shella (np. `~/.bashrc`).

Przed odinstalowaniem upewnij się, że żaden aktywny proces nie wywołuje x-cmd. Zobacz [dokumentację odinstalacji](/pl/start/uninstall.md).
