---
url: /pl/mod/dns/cookbook-2.md
---

# Wolne strony? Ustaw ten „odrzucony IP” jako swój DNS i zobacz, jak przyspiesza się pierwsze renderowanie

Klikasz link, przeglądarka kręci się przez trzy sekundy, pusty ekran przez kolejne dwie, a treść wreszcie zaczyna się pojawiać. Najpierw pomyślałem, że znowu szarpie Wi-Fi, więc zrestartowałem router. Potem pomyślałem, że mój plan szerokopasmowy jest za słaby, i byłem o krok od zmiany pakietu. A potem wykonałem jedno polecenie w terminalu i zrozumiałem, że problem nie leży w żadnej z tych rzeczy — mój DNS, taki jakim był od dnia zakupu komputera, to zawsze był domyślny serwer, który wcisnął mi operator.

**Domyślny DNS, który daje ci operator, nie jest zaprojektowany z myślą o szybkości. Jest zaprojektowany, żeby „rozwiązywać” i tyle.**

## Adres IP, który cały świat wzgardził, stał się akceleratorem sieci

Rozgrzebując to, zauważyłem coś dość interesującego.

1.1.1.1 — cztery jedynki, najbardziej zapamiętywalny adres w internecie. Ale właśnie dlatego, że jest tak łatwy do zapamiętania, niezliczeni producenci urządzeń i autorzy poradników używali go w swoich dokumentacjach jako symbolu zastępczego. Przez dekady rozproszony ruch z całego świata uderzał w ten adres. W prima aprilis 2018 roku Cloudflare ogłosiła, że zamieni ten „gorący ziemniak” w publiczny DNS, z obietnicą, że nigdy nie będzie zapisywać adresów IP ani sprzedawać danych.

**To, co naprawdę mnie w tej historii uderzyło, to nie pomysłowość Cloudflare, lecz uświadomienie, że DNS, którego używałem przez lata, może być znacznie wolniejszy niż 1.1.1.1.**

## Czas kradziony ci przez DNS operatora

Kiedy zagłębiłem się w to, jak DNS naprawdę działa, okazało się, że problem jest poważniejszy, niż myślałem.

Zapytanie DNS to pierwszy krok każdego żądania do sieci. Zanim załaduje się cokolwiek, przeglądarka musi przetłumaczyć nazwę domeny na adres IP — jeśli ten krok potrwa o 200 milisekund więcej, twoje szybkie łącze i drogi router nie mają znaczenia. A opóźnienie domyślnego DNS-u operatora bywa 5 do 10 razy wyższe niż w przypadku publicznych DNS-ów.

Ale nie chodzi tylko o wolność. Są nawet podlepsze problemy:

* **Przechwycenie do stron z reklamami**: DNS operatora czasem „pomocniczo” przekierowuje nieistniejące domeny na własną stronę wyszukiwarki. Kiedy widziałem wyskakujące reklamy, myślałem w pierwszej kolejności „ta strona ma tyle reklam” — nigdy mi nie przyszło do głowy, że winne jest DNS.
* **Zmiana DNS-u bez efektu**: kiedyś poszedłem za poradnikiem online i zmieniłem DNS, ale po otwarciu strony nic się nie zmieniło. Uznałem, że to nie działa, i po cichu przywróciłem poprzednie ustawienie. Dopiero później dowiedziałem się, że problem nie leżał w DNS-ie — moja lokalna pamięć podręczna wciąż podawała stare wyniki. Pominąłem jeden krok.

## Od „grzebania w ustawieniach systemu” do „jednego polecenia”

Jak mało zachęcające jest ręczne zmienianie DNS-u? W macOS ścieżka wygląda tak: Ustawienia systemowe → Sieć → Wi-Fi → Szczegóły → DNS → kliknij plus → wpisz adres IP → kliknij OK → kliknij Zastosuj. Siedem kroków. W Windowsie jest jeszcze gorzej. A na tym nie koniec — trzeba jeszcze wyszukać w internecie „jak wyczyścić pamięć podręczną DNS”.

Zbudowałem więc `x dns`, który kompresuje to wszystko do czterech poleceń:

* **Zobacz, co masz**: `x dns current` — dowiedz się na pierwszy rzut oka, z którego serwera DNS korzystasz.
* **Porównaj możliwości**: `x dns ls` — wypisuje Alibaba, Cloudflare, Google, DNSPod i inne, każdy oznaczony zmierzonym opóźnieniem lokalnym.
* **Przełącz jednym kliknięciem**: `x dns set` — wybierz wariant z najniższym opóźnieniem i naciśnij Enter. Działa na macOS, Linuksie i Windowsie tym samym poleceniem.
* **Zadziała natychmiast**: `x dns refresh` — czyści lokalną pamięć podręczną DNS. To dlatego moja wcześniejsza zmiana DNS-u wyglądała na bezskuteczną — zmieniłem ustawienie, ale nie wyczyściłem pamięci podręcznej.

---

Pierwszy kilometr twojej prędkości sieciowej nie powinien być hamowany przez serwer DNS operatora, o którym nigdy nie słyszałeś. Zmiana DNS-u to jedno z tych zadań „wiem, że powinienem, ale ciągle odkładam” — niech cztery polecenia to zakończą. Otwórz terminal, uruchom `x dns current` — obstawiam, że zobaczywszy wynik, zechcesz przełączyć.
