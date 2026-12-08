---
url: /pl/mod/webtop.md
---
# x webtop

Moduł webtop to opakowanie zbudowane na poleceniach Dockera, które zapewnia zaawansowane funkcje zarządzania obrazem linuxserver/webtop. Ma na celu uproszczenie sposobu, w jaki użytkownicy korzystają z obrazu linuxserver/webtop i nim zarządzają.

linuxserver/webtop to seria obrazów Dockera opartych na Linuksie, tworzonych i utrzymywanych przez społeczność linuxserver.io, umożliwiających użytkownikom płynny dostęp do środowiska pulpitu kontenera przez przeglądarkę.


::: tip
- Środowisko interaktywne ma domyślnie ustawiony alias `alias xwt='x webtop'`.
- Nazwa użytkownika administratora wewnątrz kontenera webtop to "abc", a domyślnie użycie uprawnień sudo nie wymaga hasła.
- Domyślnie kontener zezwala na dostęp wyłącznie z localhosta, a inne hosty nie mogą uzyskać do niego bezpośredniego dostępu przez `http://<IP>:<PORT>`.
- Dokumentacja linuxServer.io/webtop: https://docs.linuxserver.io/images/docker-webtop/
:::


## Przykłady

Utwórz kontener z systemem pulpitu ubuntu-kde z obrazu webtop

```sh
x webtop run ubuntu-kde
```

Utwórz kontener z systemem pulpitu arch-xfce z obrazu webtop

```sh
x webtop run arch-xfce
```

Wypisz wszystkie kontenery webtop

```sh
x webtop ps
```

Otwórz środowisko pulpitu kontenera webtop w przeglądarce

```sh
x webtop open
```

Zaloguj się do kontenera x-webtop-40000 i otwórz sesję bash

```sh
x webtop bash x-webtop-40000
```

Zatrzymaj kontener x-webtop-40000

```sh
x webtop stop x-webtop-40000
```

Usuń mapowanie katalogu HOME kontenera x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

Wymuś usunięcie wszystkich kontenerów webtop

```sh
x webtop container rmfa
```

Zainicjuj konfigurację modułu webtop.

```sh
x webtop init
```
# Wprowadzenie do modułu Webtop



Moduł Webtop upraszcza wdrażanie i użycie Webtop, łącząc otwartoźródłowe rozwiązanie zdalnego pulpitu Linux — Kasm — z obrazem kontenera `linuxserver/webtop` dostarczanym przez LinuxServer.



Ten moduł jest optymalizowany przede wszystkim dla użytkowników chińskich, koreańskich i japońskich, a także oferuje dodatkowe funkcje poprawiające wygodę pracy.



## Zaprojektowane scenariusze użycia


- Wygodnie poznawaj różne dystrybucje Linuksa i środowiska pulpitu lokalnie.
- Wykorzystuj przeglądarkę jako główne narzędzie pracy w kontenerowym środowisku pulpitu.



## Ograniczenia



Z uwagi na ostatnie krytyki chciałbym ustalić realistyczne oczekiwania, aby uniknąć nieporozumień.


- To system pulpitu zainstalowany wewnątrz kontenera, więc naturalnie różni się od dystrybucji Linuksa z pulpitem zainstalowanej na maszynie wirtualnej lub fizycznej.
- Ze względu na ograniczenia bezpieczeństwa kontenera wobec systemu hosta snap, flatpak i AppImage są bezużyteczne. Oprogramowanie pulpitu możesz jednak nadal instalować przez systemowego menedżera pakietów.  Społeczność webtop rozważa także proot-app jako rozwiązanie, o czym wspomnę później.
- Zainstalowane oprogramowanie nie da tak dopracowanego wrażenia jak aplikacje natywne na hoście.  Jednak po podniesieniu jakości strumienia do trybu bezstratnego i dzięki usprawnieniom interaktywnym kasm jest zaskakująco blisko.



Biorąc pod uwagę te ograniczenia, wartość webtop dla mojego obecnego trybu pracy opartego na wierszu poleceń jest dość ograniczona, mimo że każdy kontener zajmuje tylko 750MB-1GB pamięci RAM i w stanie bezczynności praktycznie nie obciąża CPU ani zasilania.



Obrazom webtop towarzyszą jednak kilka korzyści:


- Daje alternatywę bez wiersza poleceń użytkownikom, którzy używają kontenerów jako środowisk deweloperskich, nawet z narzędziami takimi jak przestrzenie robocze kontenerów VS Code.
- Jest przydatny dla użytkowników, którzy muszą mieć otwarte strony internetowe.
- Pozwala zamknąć w kontenerowym pulpicie konkretny przepływ pracy obejmujący strony internetowe i aplikacje lokalne, łatwo wstrzymywany, gdy nie jest używany.
- Deweloperzy mogą debugować aplikacje wprost w przeglądarce kontenerowego pulpitu, korzystając z localhost.



Jeśli znajdziesz inne ciekawe zastosowania, podziel się nimi z nami na GitHub Discussions, Bilibili lub YouTube.





## Kluczowe funkcje


- **Uproszczona obsługa:** interaktywny TUI i podpowiadanie poleceń są dostarczane przez bibliotekę skryptów x-cmd, co poprawia wrażenia z pracy.
- **Rozpoznawanie lokalizacji:** automatyczna konfiguracja języka odbywa się przy starcie kontenera, na podstawie wartości zdefiniowanych w zmiennych środowiskowych.
- **Wiele dystrybucji i środowisk pulpitu:** łatwo poznawaj różne dystrybucje Linuksa i środowiska pulpitu.
- **Podejście „przeglądarka najpierw”:** zoptymalizowane pod scenariusze, w których przeglądarka jest głównym narzędziem w kontenerowym pulpicie.
- **Dostrojenie obrazu:** ta funkcja dostarcza skrypty pozwalające modyfikować obraz bazowy, co skraca czas startu przy każdym kolejnym uruchomieniu.



## Bezpieczeństwo



Domyślnie moduł Webtop dopuszcza dostęp wyłącznie z localhost. Oznacza to, że inne hosty nie mogą bezpośrednio uzyskać dostępu do kontenerowego pulpitu przez `http://<IP>:<PORT>`.  Dlatego domyślnie ustawienie hasła kontenera nie jest obowiązkowe — dla wygody.



**Jeśli chcesz ograniczyć dostęp dla innych użytkowników, użyj opcji `--password {password}`, aby ustawić hasło.**



## Instalowanie dodatkowego oprogramowania pulpitu wewnątrz kontenera



Aby chronić bezpieczeństwo systemu hosta, kontener Webtop działa z ograniczonymi uprawnieniami.  Menedżery aplikacji takie jak Flathub, Snap i AppImage nie działają poprawnie.



Oprogramowanie można instalować następującymi metodami:


- **Systemowy menedżer pakietów:** użyj wbudowanego menedżera pakietów systemu, na przykład `apt install flameshot`.
- **proot-apps (eksperymentalne):** narzędzie [proot-apps](https://github.com/linuxserver/proot-apps) dostarczane przez LinuxServer pozwala instalować więcej aplikacji. Ta metoda zużywa jednak sporo miejsca na dysku. W przyszłości planowane są ulepszenia i szersze wsparcie.





## Ważne wskazówki dotyczące użycia KASM



Powyższa treść ma odpowiadające jej materiały demonstracyjne — zajrzyj do obrazów i demonstracji wideo na początku artykułu.



### Poprawa jakości obrazu



Domyślna wartość `stream quality` ustawiona jest na `medium`. Ponieważ jednak webtop działa bezpośrednio na lokalnym hoście, kwestia przepustowości jest mniej istotna.  Zaleca się zwiększenie jakości do `extreme`, a nawet `lossless`.



### Włączanie dźwięku


- KASM obsługuje wysokiej jakości synchronizację dźwięku.
- Kliknij lewy pasek ustawień KASM.
- U góry, na środku ekranu pojawią się trzy ikony. Środkowa włącza dźwięk, a trzecia mikrofon.



### (Dla użytkowników chińskich, japońskich i koreańskich) Metoda wprowadzania


- Najlepszą konfiguracją metody wprowadzania jest zwykle metoda wprowadzania ze środowiska hosta.
- Otwórz lewy pasek ustawień KASM.
- Znajdź „IME input mode” i kliknij, aby ją włączyć. Teraz możesz bezpośrednio korzystać z metody wprowadzania środowiska hosta w zdalnym pulpicie.



### Używanie PWA z przeglądarki Chrome


- KASM obsługuje funkcję PWA (Progressive Web App). Korzystanie z niej daje wrażenia zbliżone do natywnych aplikacji pulpitu.
- Po otwarciu strony internetowej po prawej stronie paska adresu pojawi się ikona. Najechanie na nią wyświetli podpowiedź w rodzaju „Install `40000-ubuntu-kde`”.
- Kliknij, aby zainstalować aplikację PWA. Następnie aplikacja ta może bezpośrednio otwierać aplikacje z kontenera.
- W macOS bieżące polecenie `x webtop open` najpierw spróbuje otworzyć PWA. Jeśli to się nie uda, otworzy stronę w przeglądarce. Planujemy stopniowo rozszerzać to zachowanie na Linuksa i Windowsa.



### Poza `stop`: używanie `pause`


- Gdy niektóre kontenery nie są używane, możesz je zatrzymać przez `stop`, aby zmniejszyć zużycie CPU i pamięci. Pamiętaj, że po zatrzymaniu wszystkie otwarte strony i aplikacje wewnątrz pulpitu zostaną zamknięte.
- Alternatywnie możesz użyć `pause`. Przy kolejnym `unpause` otwarte strony i aplikacje zostaną zachowane.
- Wstrzymanie zwalnia CPU, ale może nie zwolnić pamięci kontenera. Nowoczesne zarządzanie pamięcią w Linuksie jest jednak coraz bardziej wydajne, a pamięć w stanie bezczynności może zostać przeniesiona do przestrzeni wymiany lub skompresowana.  Użytkownicy mogą więc wybierać między zatrzymaniem a wstrzymaniem w zależności od scenariusza i zasobów sprzętowych.



Osobiście, z powodu częstych przejść między zadaniami deweloperskimi, przez dwa tygodnie miałem w tle uruchomione trzy kontenery webtop, nie zdając sobie z tego sprawy.  W tym czasie nie zauważyłem żadnego istotnego wpływu na CPU, pamięć, czas pracy na baterii ani na wydzielanie ciepła — choć możliwe, że po prostu jestem mało wyczulony na takie rzeczy.



## Dla zaawansowanych użytkowników: zarządzanie katalogiem HOME kontenera



**TLDR**:



Zakładając, że uruchamiasz kontener o nazwie `40000-ubuntu-kde`:


- użycie `x webtop rm x-webtop-40000` lub `docker rm x-webtop-40000` usunie tylko sam kontener.  Nie usunie katalogu domowego kontenera (`/config`). Wynika to z tego, że moduł webtop tworzy na maszynie hosta katalog i mapuje go na `/config` wewnątrz kontenera przy starcie.
- Aby uzyskać dostęp do tego katalogu, możesz skorzystać z interaktywnej opcji `x webtop home cd` dostępnej w `x webtop ps`.
- Alternatywnie możesz dowiedzieć się więcej o zarządzaniu katalogiem domowym za pomocą `x webtop home -h`.  W przyszłości planujemy dodać funkcje takie jak kopia zapasowa i klonowanie.  Na razie możesz zarządzać tym katalogiem jak każdym innym folderem w systemie — zrobić kopię, dostosować go lub sklonować w razie potrzeby.



Aby wykonać kopię zapasową lub sklonować katalog domowy kontenera, musisz zrozumieć, jak mapujemy porty, nazwy kontenerów i dane katalogu domowego.  Więcej szczegółów znajdziesz poniżej.



Zrozumienie naszego projektu mapowania portów, nazw kontenerów i katalogu HOME jest niezbędne do wykonania kopii zapasowej lub sklonowania katalogu HOME środowiska kontenera.



### Konwencja portów i nazw kontenerów



Moduł Webtop wprowadza konwencję, w której każda kombinacja system–desktop ma stały prefiks portu:



Na przykład:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Zakładając, że użytkownik uruchamia jednocześnie maksymalnie 10 lokalnych pulpitów kontenerowych:


- Pierwszy kontener ubuntu-kde eksponuje port kasm jako `40000`, drugi używa `40010` i tak dalej.
- Pierwsza instancja debian-mate eksponuje port kasm jako `41100`, druga używa `41110` i tak dalej.



Zarezerwowaliśmy dziewięć portów na mapowanie do każdego kontenera.



**Kontenery są nazywane `x-webtop-<PORT>`**, a domyślna nazwa karty webowej lub PWA to `<PORT>-<OS>-<DESKTOP>`.



Na przykład kontener o nazwie `x-webtop-40000` będzie miał odpowiadającą mu kartę o nazwie `40000-ubuntu-kde`.



Ponieważ użytkownicy zwykle trzymają się jednej kombinacji OS–DESKTOP, po kilku użyciach szybko zapamiętują ten schemat.  Choć podejście to kosztuje trochę elastyczności, eliminuje konieczność nadawania nazw za każdym razem.  Rozważamy sposoby na włączenie własnych etykiet w przyszłości.





### Projekt trwałości katalogu HOME


- **Domyślne mapowanie:** katalog HOME kontenera (`$HOME`) jest automatycznie mapowany na `/config` w systemie plików hosta.
- **Spójne UID i GID:** UID i GID użytkownika kontenera są utrzymywane zgodne z hostem, co zapewnia właściwe uprawnienia do plików.



**Brak utraty danych katalogu HOME przy restarcie**



O ile dane HOME na hoście nie zostaną jawnie usunięte, przy każdym restarcie kontenera — o ile nazwa kontenera pozostaje ta sama — poprzednie dane HOME są automatycznie mapowane na nowy kontener. Zachowuje to ustawienia takie jak:


- Konfiguracje pulpitu (tapeta i motywy)
- Zainstalowane oprogramowanie x-cmd i proot-apps



### Zapobieganie konfliktom i pomyłkom



Ten sam ciąg kombinacji system/desktop korzysta z tego samego ciągu portów i nazw kontenerów, co zapewnia, że dane konfiguracyjne różnych systemów i pulpitów nie mieszają się w jednym katalogu HOME.



### Oprogramowanie proot-apps



proot-apps to kontenerowy menedżer oprogramowania pulpitu dostarczany przez LinuxServer.



Podobnie jak w x-cmd, oprogramowanie instalowane jest w przestrzeni użytkownika, co eliminuje potrzebę uprawnień i modyfikowania globalnych zależności.  Oprogramowanie pozostaje na miejscu przy kolejnym wczytaniu tego samego katalogu HOME. Główną wadą jest znaczny rozmiar oprogramowania, wynikający z technologii proot.



Aktywnie badamy i ulepszamy powiązane technologie, a w przyszłości planujemy zapewnić szersze wsparcie.



## Inne kwestie



### Kluczowe problemy z wrażeniami użytkownika przy zdalnych pulpitach



Aby kontenerowe rozwiązanie pulpitu było skuteczne, musi rozwiązać dwa kluczowe wyzwania, z którymi kasm radzi sobie wyjątkowo dobrze:


1. Obsługa chińskiej metody wprowadzania — korzystanie z lokalnej metody wprowadzania ma kluczowe znaczenie.
2. Odtwarzanie wideo
3. Odtwarzanie dźwięku



Kwestia 1:  odkryłem potrzebę włączenia tej opcji w ustawieniach podczas świąt 1 października.



Kwestia 3: w wersji kasm nie znalazłem rozwiązania, choć w obrazie webtop włączenie dźwięku jest proste.





### Powody, dla których nie używamy obrazu kasm:


- Strategia deweloperska postawiła najpierw moduł kasm, a rozwój webtop nastąpił później.
- Obraz kasm zakłada środowisko zdalnego serwera, a więc domyślnie wymaga konfiguracji certyfikatu, HTTPS i ustawienia hasła.  x-cmd jest jednak nastawione na lokalne uruchamianie w celach testowania, sandboxu i rozwoju.
- Obraz webtop lepiej pasuje do tego modelu lokalnego użytkowania.  Co więcej, autor webtop rozwiązuje wyzwania z instalacją oprogramowania pulpitu (obecne w obu projektach) za pomocą proot-apps.
- Moduł kasm nie jest obecnie częścią publicznego wydania x-cmd.  Przyszły rozwój i plany wydań kasm będą miały inny cel.



## Plany na przyszłość


- Automatyczna instalacja lokalnej wersji x-cmd przy starcie kontenera.
- Dodanie podpoleceń `clone` i `backup`.
- Bezpieczne udostępnianie lokalnego pulpitu.
- Więcej opcji dostosowywania.
- Optymalizacja zużycia miejsca przez proot-apps.
- Wsparcie dla generowania plików Docker Compose.
- Ewentualne wdrożenie rozwiązania serwerowego Webtop.



Ta wersja daje jaśniejszy opis funkcji modułu Webtop, polityk bezpieczeństwa, metod instalowania oprogramowania i planów na przyszłość, a także praktyczne wskazówki zorientowane na wrażenia użytkownika.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop --init](/pl/mod/webtop/--init.md) | Zainicjuj konfigurację za pomocą formularza interaktywnego |
| [x webtop --cfg](/pl/mod/webtop/--cfg.md) | Zarządzanie konfiguracją |
| [x webtop --cur](/pl/mod/webtop/--cur.md) | Konfiguracja webtop zarządzająca bieżącą sesją |
| [x webtop ls](/pl/mod/webtop/ls.md) | Wypisz obrazy dostępne w webtop |
| [x webtop open](/pl/mod/webtop/open.md) | Otwórz pulpit kontenera webtop w przeglądarce lub odwiedź powiązaną stronę zasobów |
| [x webtop home](/pl/mod/webtop/home.md) | Zarządzanie mapowaniem katalogu HOME dla kontenera webtop |
| [x webtop image](/pl/mod/webtop/image.md) | Zarządzanie obrazem webtop |
| [x webtop container](/pl/mod/webtop/container.md) | Zarządzanie kontenerem webtop |
| [x webtop run](/pl/mod/webtop/run.md) | Utwórz i uruchom nowy kontener z obrazu webtop |
| [x webtop ps](/pl/mod/webtop/ps.md) | Wypisz wszystkie kontenery webtop |
| [x webtop stop](/pl/mod/webtop/stop.md) | Zatrzymaj kontener webtop |
| [x webtop restart](/pl/mod/webtop/restart.md) | Uruchom ponownie kontener Webtop |
| [x webtop start](/pl/mod/webtop/start.md) | Uruchom zatrzymany kontener Webtop |
| [x webtop rm](/pl/mod/webtop/rm.md) | Usuń kontener webtop |
| [x webtop pause](/pl/mod/webtop/pause.md) | Wstrzymaj wszystkie procesy w kontenerze webtop |
| [x webtop unpause](/pl/mod/webtop/unpause.md) | Wznów procesy w kontenerze webtop |
| [x webtop bash](/pl/mod/webtop/bash.md) | Zaloguj się do kontenera webtop i otwórz sesję bash |
| [x webtop all](/pl/mod/webtop/all.md) | Zarządzaj wszystkimi kontenerami webtop jednym kliknięciem |
