---
url: /pl/mod/plwr/cookbook-1.md
---

# Jak zrobić zrzut strony WWW

Ostatnio chciałem udostępnić kilka ciekawych stron w mediach społecznościowych. Część serwisów nie rozpoznaje poprawnie linków zewnętrznych. Obraz pozwala też szybko zobaczyć to, co ważne, i nadaje się na notatkę. Potrzebowałem więc prostego sposobu, żeby wyeksportować stronę WWW jako obraz i ją udostępnić.

Poniżej trzy sytuacje i dopasowany sposób zamiany strony WWW na obraz.

## Wiersz poleceń x-cmd: `x plwr shot`

To rozwiązanie opiera się na Playwright.

## Najprostszy sposób -- rozszerzenie przeglądarki

Jeśli nie potrzebujesz przetwarzania wsadowego, rozszerzenie przeglądarki jest najprostszą opcją.

Teraz używam GoFullPage.

Rozszerzenie może też trzymać się ustawień przeglądarki (na przykład proxy). `x plwr shot` nie korzysta natomiast z bieżącej konfiguracji przeglądarki.

Zanim użyjesz dowolnego rozszerzenia, dokładnie sprawdź, jakich uprawnień żąda.

## Inne konwertery online

Poniższe strony mają reklamy. Uważaj też na prywatność.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): zaawansowane ustawienia parametrów
- [i2img](https://www.i2img.com/url-to-image): obsługuje 800px, 1280px i 1440px oraz pozwala wybrać jpeg, png albo webp

Możesz też poszukać sam:

- W DuckDuckGo [szukaj webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- W Bing [szukaj webpage to picture](https://www.bing.com/search?q=webpage+to+picture)

## Inne rozwiązania, których nie przyjąłem

To, że ich nie przyjąłem, nie znaczy, że nie działają albo są słabe. Po prostu jeszcze ich nie sprawdzałem i nie zaglądałem głębiej w jakość projektów.

Uważam, że takie rozwiązanie musi naprawdę rysować HTML, więc potrzebuje popularnego, powszechnie używanego szkieletu przeglądarki. Starsze albo niszowe podejścia mają kłopoty w szczegółach.

Dlatego nie poszedłem w CutyCapt oparte na Qt WebKit.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
