---
url: /pl/mod/scoop/cookbook-1.md
---

# x scoop - ulepszone doświadczenie z Scoop

## Wprowadzenie

`x scoop` to rozbudowane narzędzie do zarządzania pakietami w Windows oparte na Scoop. Sam Scoop to potężny menedżer pakietów, podobny do apt czy yum w Linuxie, ale `x scoop` go usprawnia, czyniąc go bardziej przyjaznym i wydajnym.

## Kluczowe możliwości

::::ul
:::li Automatyczne pobieranie
`x scoop` upraszcza procesy instalacji, aktualizacji i odinstalowywania w Scoop, bez konieczności przechodzenia między różnymi terminalami
:::

:::li Wzrost wydajności
Integruje `scoop-search`, co zdecydowanie przyspiesza wyszukiwanie oprogramowania i wyraźnie poprawia doświadczenie użytkownika
:::

:::li Konfiguracja mirrorów
Jednoklikowe ustawienie krajowych mirrorów (na przykład Gitee), aby przyspieszyć pobieranie, szczególnie dla użytkowników w Chinach kontynentalnych
:::

:::li Mocne uzupełnianie
Zapewnia inteligentne uzupełnianie poleceń, dzięki czemu szybciej wpisujesz polecenia
:::

:::li Obsługa proxy
Łatwo skonfiguruj i używaj proxy sieciowego, aby omijać ograniczenia sieciowe
:::

:::li Rozbudowane rozszerzenia
Dostarcza bogaty zestaw podpoleceń, takich jak `x scoop qs` (szybkie wyszukiwanie), `x scoop ls` (lista zainstalowanych aplikacji), `x scoop config` (zarządzanie konfiguracją) i inne
:::

:::li Integracja z wyszukiwarką DuckDuckGo
Wygodnie przeszukuj materiały związane ze Scoop za pomocą DuckDuckGo
:::

:::li Wyszukiwanie wspierane przez AI
Współpracuje z modułem AI, aby podsumowywać i filtrować wyniki wyszukiwania, dostarczając bardziej precyzyjnych informacji
:::
::::

## Szybki start

### Instalacja

Najpierw musisz zainstalować Scoop. Szczegółowe instrukcje instalacji znajdziesz w oficjalnej dokumentacji Scoop. Po instalacji możesz zacząć używać `x scoop`.

### Podstawowe użycie

Oto kilka najczęściej używanych poleceń `x scoop`:

::::ul
:::li Instalowanie oprogramowania
`x scoop install <package>` na przykład: `x scoop install 7zip`
:::

:::li Aktualizowanie oprogramowania
`x scoop update <package>` albo `x scoop update`, aby zaktualizować całe oprogramowanie
:::

:::li Odinstalowywanie oprogramowania
`x scoop uninstall <package>`
:::

:::li Lista zainstalowanego oprogramowania
`x scoop ls` albo `x scoop list`
:::

:::li Wyszukiwanie oprogramowania
`x scoop search <keyword>` albo szybsze `x scoop qs <keyword>`
:::

:::li Informacje o oprogramowaniu
`x scoop info <package>`
:::

:::li Lista całego oprogramowania do instalacji
`x scoop la`
:::

:::li Zarządzanie mirrorami
`x scoop mirror set gitee` (ustaw mirror Gitee)
:::

:::li Konfiguracja proxy
`x scoop config proxy http://your_proxy:port`
:::

:::li Włączanie/wyłączanie aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li Użycie wyszukiwarki DuckDuckGo
`x scoop : <keyword>` (na przykład: `x scoop : 7zip`)
:::

:::li Użycie wyszukiwania wspieranego przez AI
`x scoop :: <keyword>` (na przykład: `x scoop :: bucket`)
:::
::::

### Zaawansowane użycie

#### Korzystanie z plików konfiguracji

`x scoop` obsługuje pliki konfiguracji. Konfiguracją możesz zarządzać poleceniem `x scoop config`, na przykład ustawiając proxy czy mirrory.

#### Korzystanie z różnych Bucketów

Scoop obsługuje wiele Bucketów (źródeł oprogramowania). Nowy Bucket dodasz poleceniem `x scoop bucket add <bucket>`, a potem zainstalujesz z niego oprogramowanie. Na przykład: `x scoop bucket add extras`

#### Wykonywanie natywnych poleceń Scoop

Jeśli musisz wykonać natywne polecenie Scoop, użyj `x scoop -- <scoop command>`. Na przykład: `x scoop -- bucket list`

## Przykłady

::::ul
:::li Instalacja 7zip przez mirror Gitee
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li Instalacja oprogramowania przez proxy
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li Szybkie wyszukiwanie VSCode
```bash
x scoop qs vscode
```
:::

:::li Przeszukiwanie Bucketów Scoop za pomocą DuckDuckGo
```bash
x scoop : bucket
```
:::

:::li Podsumowanie informacji o Bucketach Scoop za pomocą AI
```bash
x scoop :: bucket
```
:::
::::

## Podsumowanie

`x scoop` znacząco upraszcza korzystanie z Scoop i dodaje wiele dodatkowych możliwości, podnosząc wydajność i poprawiając doświadczenie użytkownika. Niezależnie od tego, czy jesteś początkujący, czy doświadczony użytkownik, zyskasz na jego używaniu. Więcej informacji znajdziesz na [oficjalnej stronie x-cmd](https://x-cmd.com).
