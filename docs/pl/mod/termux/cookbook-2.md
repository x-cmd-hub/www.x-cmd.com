---
url: /pl/mod/termux/cookbook-2.md
---

# Budowanie przenośnego środowiska deweloperskiego Linuxa z Termux
## Termux + PRoot: uruchamianie podsystemu Linuxa na urządzeniach mobilnych
Wykorzystując Termux i narzędzie `proot-distro`, użytkownicy mogą uruchamiać w systemach Android wiele popularnych dystrybucji Linuksa (takich jak Ubuntu, Debian, Alpine i inne). Zapewnia to stosunkowo kompletne środowisko Linuxa bez potrzeby uprawnień root. Dzięki technologii PRoot, która symuluje `chroot`, dystrybucje te działają w przestrzeni użytkownika, zapewniając pewien stopień izolacji i przenośności.

Aby zmniejszyć złożoność obsługi, `x-cmd` opakowuje procesy instalacji, uruchamiania i zarządzania. Pozwala to użytkownikom szybko wdrażać podsystemy Linuksa za pomocą prostszych poleceń.

---
## Czym jest proot-distro?

`proot-distro` to zalecane narzędzie do zarządzania podsystemami Linuksa w Termuxie. Wykorzystuje przede wszystkim technologię **PRoot** do tworzenia środowiska kontenera Linuksa w trybie użytkownika, co sprawia, że nadaje się do urządzeń bez dostępu root.

### Cechy:
- **Obsługa wielu dystrybucji**: Ubuntu, Debian, Fedora, Alpine i inne.
- **Izolacja systemu plików**: każda dystrybucja ma własny, niezależny katalog główny.
- **Działanie w przestrzeni użytkownika**: nie wpływa na sam system Android i nie wymaga modyfikacji partycji systemowych.
- **Łatwe zarządzanie**: wszystkie dane dystrybucji mieszczą się w katalogu użytkownika Termuxa, co pozwala na elastyczne przenoszenie i sprzątanie.

### x-cmd poprawia doświadczenie z proot-distro
`x-cmd` udostępnia opakowane polecenia, takie jak `m pd` (do zarządzania dystrybucjami) i `m prun` (do uruchamiania dystrybucji), pomagając ci bardziej intuicyjnie współpracować z podsystemami Linuksa.

- Instalacja lub usuwanie dystrybucji jednym kliknięciem.
- Automatyczna konfiguracja krajowych źródeł mirrorów (tam, gdzie to możliwe).
- Uproszczona struktura poleceń i jednolite doświadczenie pracy.

> W Termuxie `x-cmd` domyślnie udostępnia polecenie `m` jako alias dla `x termux`, co ułatwia wywoływanie. Wszystkie dalsze przykłady poleceń używają prefiksu `m`.

**Przykład: instalacja i uruchomienie Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Instaluje i uruchamia podsystem Ubuntu
```
**Uruchamianie innych środowisk Linuksa**
```bash
m alp   # Uruchamia Alpine
m fed   # Uruchamia Fedora
```

## Wyjaśnienie podstawowych poleceń: seria `m pd`

`m pd` to skrót od `x termux pd` pełniący rolę punktu wejścia do zarządzania proot-distro. Obsługuje takie operacje jak oglądanie, instalowanie i usuwanie dystrybucji:
1. Zobacz listę obsługiwanych dystrybucji Linuksa.
```bash
m pd ls
```
2. Zainstaluj podsystem Debiana.
```bash
m pd install debian
```
3. Usuń podsystem Ubuntu (czyli posprzątaj pobrany rootfs i konfigurację środowiska).
```bash
m pd remove ubuntu
```
> Możesz to sobie wyobrazić jako "menedżer pakietów", ale zamiast pojedynczych pakietów zarządza całymi dystrybucjami.

---
## Przyspieszenie mirrorów proot-distro dla regionu Chin

Ponieważ część mirrorów proot-distro jest hostowana na zagranicznych platformach, takich jak GitHub, dostęp z Chin może być wolny. Aby temu zaradzić, x-cmd podjął następujące działania:
```bash
# Użyj podpolecenia `cnpatch`, aby przyspieszyć pobieranie w regionie Chin
m pd cnpatch
```
1. **Hostowanie mirrora**: x-cmd hostuje mirror `proot-distro` na Codebergu.
2. **Zoptymalizowane pobieranie**: ponieważ proot-distro nie oferuje wbudowanego mechanizmu zmiany źródeł, x-cmd kopiuje i modyfikuje skrypt proot-distro w trakcie działania. Dzięki temu pobieranie odbywa się z **Codebergu**, a równocześnie wykorzystuje `aria2`, aby zapewnić możliwość wznawiania pobierania i zachować jego jakość.

---
## Dostęp do plików: jak udostępniać dane?
`proot-distro` domyślnie montuje następujące katalogi:
* `~/storage`: autoryzowane przez Termuxa pamięć zewnętrzna Androida (na przykład Downloads, Pictures, DCIM i inne)
* `~`: twój katalog domowy Termuxa

Dzięki temu możesz bezpośrednio manipulować plikami telefonu z wnętrza dystrybucji. Na przykład:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
W ten sposób możesz edytować pliki pobrane na telefonie z poziomu Ubuntu, a nawet użyć `python` do przetwarzania zdjęć, `ffmpeg` do transkodowania wideo albo `awk` do przetwarzania danych logów.

## Podsumowanie: praktyczny zestaw narzędzi rozszerzający możliwości Termuxa
Łącząc Termux z opakowanymi poleceniami dostarczanymi przez x-cmd, użytkownicy mogą szybko wdrażać i uruchamiać wiele podsystemów Linuksa na urządzeniach z Androidem. Takie rozwiązanie sprawdza się w mobilnym rozwoju, zdalnej administracji, nauce i testach. Cały proces nie opiera się na uprawnieniach root, a przepływ konfiguracji jest uproszczony, co czyni go idealnym dla użytkowników potrzebujących działającego środowiska terminalowego.
