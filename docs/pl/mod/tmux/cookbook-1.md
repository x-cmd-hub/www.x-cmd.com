---
url: /pl/mod/tmux/cookbook-1.md
---

# Tmux trudny w konfiguracji lub w użyciu? `x tmux` obniża koszt wejścia i codziennej pracy

![x tmux](/pl/image/mod/tmux.1_1.webp)

Tmux poleca się ze względu na trwałe sesje zdalne i wiele okien na jednym ekranie — brzmi świetnie. Kiedy jednak spróbujesz go naprawdę użyć, historia się zmienia: jaki jest prefiks, jak zagnieżdżają się sesje i okna, od czego zacząć z `.tmux.conf`. Dokumentacja i wpisy mnożą się, **ale podstawowe skróty pozostają rozproszone** — a zapał często opada, zanim w ogóle zaczniesz.

Sens modułu `tmux` jest prosty: **usunąć barierę w używaniu tmux** — nie powinieneś stać się "ekspertem od konfiguracji", zanim tmux w ogóle zacznie być użyteczny. Tmux warto mieć na dłużej; ścieżka wejścia nie powinna wymagać "najpierw skończ pół strony konfiguracji".

**`x tmux` najpierw kładzie warstwę potrzebną do codziennej pracy**: kolory, mysz, przewijanie, menu po kliknięciu prawym, kopiowanie, pasek stanu — te małe, ale niezbędne elementy — żebyś miał punkt wyjścia, a głębsze opcje mógł rozwijać, kiedy zechcesz. Nie zastępuje tmux; to szybsza droga do działającego tmux przy realnych zadaniach.

## Pierwsze kroki

::::ol
:::li Zainicjuj konfigurację
W terminalu uruchom **`x tmux --setup`**, a następnie zrestartuj tmux lub otwórz nową sesję, aby konfiguracja zadziałała.
:::

:::li Szybko dołącz do sesji lub utwórz nową
Uruchom **`x tmux :session-name`** (na przykład **`x tmux :asd`**).
:::

:::li Codzienna praca wewnątrz tmux
Używaj myszy do przełączania okien i przeciągania podziałów; aby otworzyć **menu w popup**, naciśnij <kbd>Control</kbd> + <kbd>b</kbd> (prefiks), a **następnie** naciśnij <kbd>b</kbd>
:::

:::li Pomoc i podpolecenia
Uruchom **`x tmux --help`** albo przeczytaj dokumentację modułu x-cmd i w razie potrzeby połącz natywne flagi tmux.
:::
::::

::: tip
Na szybki test w praktyce: uruchom **`x tmux --setup`**, a następnie **`x tmux :any-session-name-you-like`**. Wewnątrz tmux naciśnij <kbd>Control</kbd> + <kbd>b</kbd>, **a potem** <kbd>b</kbd>, aby otworzyć **menu w popup**.
:::

## Co ten moduł naprawia

::::ul
:::li Konfiguracja to ból? Jedno polecenie wystarczy
```sh
x tmux --setup
```

**Własna konfiguracja albo sklejanie `.tmux.conf`** — **pominięcie jednego elementu często psuje wrażenia**; to, co naprawdę przewleka, to zwykle takie potrzeby interakcji:

1. **Wyświetlanie**: czy true color i motywy pasują do twojego terminala, jak czyta się pasek stanu — inaczej sesja wygląda szaro i nieczytelnie.
2. **Mysz i przewijanie**: klikanie okien, przeciąganie podziałów, wygoda kółka myszy — bez tego zostajesz zmuszony zapamiętywać skróty.
3. **Kopiowanie i schowek systemowy**: czy zaznaczenia trafiają do schowka i działają z wklejaniem w terminalu.
4. **Menu po kliknięciu prawym**: typowe akcje z menu — podziały, nowe okna, drzewo sesji, nowe lub zamknięte okno albo sesja; **zmiana maszyny, terminala lub wersji tmux oznacza, że często musisz to ogarniać od nowa**.

**`x tmux --setup` stosuje wybrane ustawienia domyślne**: x-cmd utrzymuje tę konfigurację w repozytorium i podpina ją do `~/.tmux.conf` (tworząc plik, jeśli go nie ma). Powyższe obszary są pokryte ustawieniami domyślnymi ukierunkowanymi na typowe użycie; po restarcie albo otwarciu nowej sesji tmux pracujesz z tym zestawem. Dla osobistych poprawek dopisz lub nadpisz fragmenty w `~/.tmux.conf`.
:::

:::li Polecenia i skróty trudne do zapamiętania? Zacznij od tego akordu

Naciśnij <kbd>Control</kbd> + <kbd>b</kbd> (prefiks), **a potem** <kbd>b</kbd>


To otwiera **menu w popup** — podziały, nowe okna, drzewo sesji i inne typowe akcje są tam; nie musisz na początku znać całej tabeli skrótów.
![x tmux popup](/pl/image/mod/tmux.1_2.webp)
:::

:::li Ciągle zapominasz, jak wejść do sesji? Zapamiętaj tylko `x tmux :<session-name>`
Kiedyś rozgałęziałeś się w zależności od tego, czy sesja już istnieje:
1. **Brak sesji** → **`tmux new -s session-name`** (lub `new-session`)
2. **Sesja istnieje** → **`tmux attach -t session-name`**
3. Często **`tmux ls`** pomiędzy, aby zobaczyć, co działa

Teraz **`x tmux :<session-name>`**, na przykład:

```sh
# Dołącz do asd; utwórz sesję o nazwie asd, jeśli jeszcze nie istnieje
x tmux :asd
```
![x tmux quick_session](/pl/image/mod/tmux.1_3.webp)
:::

:::li Jak zainstalować tmux? Zostaw to `x tmux`
`x tmux` wykrywa, czy tmux jest zainstalowany, i **w razie potrzeby pobiera go na żądanie**, a następnie uruchamia jak zwykle
:::
::::

## Najczęściej zadawane pytania

:::details Czym x tmux różni się od samego zainstalowania tmux? {open}
1. **Warstwa łatwego startu** ma cię doprowadzić **do tmux, z którego szybko zaczniesz korzystać**: od razu podpina mysz, **menu w popup**, schowek i przewijanie, pasek stanu — **podstawowa interakcja** działa już od pierwszej sesji.
2. Skróty sesji, aliasy i menu ograniczają to, co musisz pamiętać. **W rzeczywistości nadal działa systemowe polecenie `tmux`** — oficjalna składnia i podpolecenia (takie jak `attach`, `ls`) działają dalej; nie jesteś zamknięty w równoległej gramatyce.
:::

:::details Masz już własny `.tmux.conf`? {open}
Traktuj to, co daje x-cmd, jako **fundament**: we własnym pliku nadpisuj lub dopisuj, co chcesz; pozostaje to zgodne ze stockowym tmux. Aby usunąć integrację z x-cmd:

```sh
x tmux --clear
```

:::

:::details Kopiowanie, mysz lub przewijanie nie działają jak w dokumentacji? {open}
Zachowanie schowka, kółka myszy i prawego przycisku zależy od **wersji tmux, terminala i systemu** — Twoje lokalne środowisko ma tu ostatnie słowo; konfiguracja ma na celu objąć typowe przypadki, ale czasem wciąż potrzebna będzie mała lokalna poprawka.
:::

:::details Jak dodać symbole lub strzałki do paska stanu? {open}
1. Zaleca się moduł **`x font`**, aby zainstalować [Nerd Fonts](https://www.nerdfonts.com/) i ustawić w terminalu jedną z tych czcionek; więcej szczegółów → [moduł font](/pl/mod/font.md)
2. W `~/.tmux.conf` dodaj poniższe <mark>przed</mark> linią `# boot up x-cmd` (zapisz, a następnie zrestartuj lub przeładuj tmux, aby zadziałało):

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
