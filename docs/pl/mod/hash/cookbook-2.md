---
url: /pl/mod/hash/cookbook-2.md
---

# Czy MD5 jest bezpieczny?

W dziedzinie bezpieczeństwa informacji przechowywanie i ochrona haseł stanowią kwestię fundamentalną. MD5 (Message-Digest Algorithm 5), jako powszechnie używana funkcja skrótu, często staje się przedmiotem dyskusji o swoim bezpieczeństwie: „Czy MD5 jest bezpieczny?” To pytanie nie ma prostej odpowiedzi „tak” lub „nie”; zależy od konkretnego scenariusza zastosowania i sposobu implementacji. Ten artykuł zagłębi się w bezpieczeństwo MD5 i przyjrzy bezpieczniejszym praktykom, które powinniśmy stosować przy współczesnym przechowywaniu haseł i weryfikowaniu integralności danych.

## TLDR

1.  W scenariuszach skrótów informacji nadal ma zastosowanie (ale miej świadomość ryzyka kolizji; nie nadaje się do zastosowań o wysokim poziomie bezpieczeństwa).
2.  Do przechowywania haseł — niebezpieczny.
3.  Do zapobiegania manipulacji danymi — narażony na kolizje skrótów, niebezpieczny.

## Istota i ograniczenia MD5

MD5 to kryptograficzna funkcja skrótu, która przyjmuje dane wejściowe o dowolnej długości (na przykład hasło lub plik) i generuje wyjście o stałej długości (128 bitów, zwykle zapisywane jako 32-znakowy ciąg szesnastkowy), zwane wartością skrótu lub skrótem wiadomości. MD5 pierwotnie zaprojektowano do weryfikowania integralności danych, czyli do porównywania wartości MD5 pliku w celu potwierdzenia, czy nie został zmieniony podczas przesyłania.

**Cechy MD5:**
1.  **Funkcja jednokierunkowa:** teoretycznie nie da się odtworzyć danych wejściowych na podstawie wartości skrótu.
2.  **Stała długość wyjścia:** niezależnie od długości danych wejściowych wyjściowa wartość skrótu ma zawsze tę samą długość.
3.  **Efekt lawinowy:** nawet drobna zmiana danych wejściowych daje zupełnie inną wartość skrótu.
4.  **Szybkie obliczenia:** MD5 jest wyjątkowo wydajne obliczeniowo.

Jednak „szybkość” i „jednokierunkowość” MD5 paradoksalnie stają się lukami bezpieczeństwa w scenariuszach przechowywania haseł.

## MD5 do przechowywania haseł: dlaczego nie jest już zalecane

W przeszłości MD5 powszechnie stosowano do przechowywania haseł dzięki jego właściwości jednokierunkowej. Deweloperzy sądzili, że przechowując wyłącznie skrót MD5 hasła, atakujący nie zdobędą haseł użytkowników nawet przy wycieku bazy danych. Jednak wraz ze wzrostem mocy obliczeniowej i rozwojem technik ataku MD5 nie jest uznawany za bezpieczny algorytm skrótów haseł, zwłaszcza bez dodatkowych środków ochrony.

**Główną przyczyną jest „atak tablicy tęczy" (rainbow table attack):**

Tablica tęczy to wstępnie obliczona tablica wartości skrótów i odpowiadających im danych wejściowych (haseł). Ponieważ obliczanie MD5 jest bardzo szybkie, atakujący mogą wstępnie wygenerować ogromną bazę zawierającą popularne hasła i ich wartości MD5. Gdy tylko uda im się uzyskać wyciekłe wartości MD5, mogą szybko znaleźć odpowiadające im hasła, po prostu wyszukując je w tablicy tęczy — bez żadnych złożonych obliczeń.

Na przykład, jeśli Twoje hasło to „password123”, jego wartość MD5 to `202cb962ac59075b964b07152d234b70`. Atakujący musi jedynie wyszukać tę wartość w tablicy tęczy, aby szybko znaleźć odpowiadające jej hasło.

### „Solowanie": pierwszy krok do wzmocnienia bezpieczeństwa skrótów haseł

Aby przeciwdziałać atakom tablic tęczy, wprowadzono koncepcję „solowania".

**Czym jest „sól"?**
„Sól” to losowo wygenerowany ciąg znaków, który jest łączony z oryginalnym hasłem użytkownika (zazwyczaj przez konkatenację) przed obliczeniem skrótu. Wartość soli jest unikalna dla każdego użytkownika i zwykle zapisywana razem z wartością skrótu w bazie danych (sól jest przechowywana w postaci jawnej, ponieważ jej celem jest zwiększenie złożoności skrótu, a nie przechowywanie w tajemnicy).

**Jak solowanie przeciwdziała tablicom tęczy?**
Dzięki solowaniu nawet jeśli dwóch użytkowników ustawi to samo hasło, ich różne wartości soli dadzą zupełnie różne końcowe wartości skrótu. Oznacza to, że atakujący nie mogą już używać jednej ogólnej tablicy tęczy do złamania wszystkich haseł. Musieliby wygenerować osobną tablicę tęczy dla każdej unikalnej wartości soli, co znacząco zwiększa koszt obliczeniowy i zapotrzebowanie na pamięć ataku, czyniąc go nieopłacalnym.

**Przykład:**
*   Hasło użytkownika A: „password123", sól: „abcde" -> MD5(„password123abcde") -> Wartość skrótu A
*   Hasło użytkownika B: „password123", sól: „fghij" -> MD5(„password123fghij") -> Wartość skrótu B

Wartość skrótu A i wartość skrótu B będą zupełnie różne.

### Bezpieczniejsze algorytmy skrótów haseł: wolne funkcje skrótów

Choć solowanie skutecznie przeciwdziała tablicom tęczy, wrodzona szybkość MD5 pozostaje słabością. Atakujący nadal mogą złamać solone skróty MD5 metodą siłową (próbując haseł po kolei i obliczając ich skróty). Jeśli obliczanie MD5 jest szybkie, atakujący może testować miliardy kombinacji haseł na sekundę.

Aby rozwiązać ten problem, współczesne przechowywanie haseł zaleca stosowanie „wolnych funkcji skrótów", znanych także jako „funkcje skrótu adaptacyjne" lub „funkcje wyprowadzania kluczy" (KDF). Algorytmy te są zaprojektowane tak, aby celowo angażowały więcej zasobów obliczeniowych (czasu CPU, pamięci), przez co istotnie spowalniają ataki siłowe.

**Typowe wolne algorytmy skrótów:**
1.  **bcrypt:** oparty na szyfrze Blowfish, steruje liczbą iteracji obliczeń za pomocą „czynnika pracy" lub „czynnika kosztu", który można dynamicznie dostosowywać do wydajności sprzętu, aby utrzymać określony czas obliczeń.
2.  **scrypt:** oprócz zużycia CPU zwiększa również zużycie pamięci, co utrudnia masowe ataki równoległe z użyciem specjalistycznego sprzętu (na przykład GPU).
3.  **Argon2:** zwycięzca konkursu Password Hashing Competition (PHC) z 2015 roku, oferuje wyższe bezpieczeństwo i elastyczność, pozwalając konfigurować czas CPU, pamięć i równoległość.

Wszystkie te algorytmy mają wbudowane mechanizmy solowania i pozwalają regulować swoją „wolność” przez konfigurację liczby iteracji lub zużycia pamięci, dostosowując się do przyszłego wzrostu mocy obliczeniowej.

### Po wycieku bazy danych — jakie znaczenie ma łamanie haseł?

Niektórzy mogą zapytać: „Skoro baza danych i tak została naruszona, a informacje wyciekły, jaki sens ma łamanie haseł?” To pytanie jest kluczowe, ponieważ szkoda wynikająca ze złamanych haseł sięga znacznie dalej niż sam wyciek:

1.  **Dostęp do legalnych witryn:** po złamaniu haseł atakujący mogą użyć ich bezpośrednio, aby zalogować się na przejętej witrynie, uzyskać dane osobowe użytkowników, wykonać nielegalne operacje, a nawet wcielić się w użytkowników.
2.  **Ataki typu „credential stuffing":** to jeden z najczęstszych ataków następujących po wycieku. Wiele osób z nawykiem używa tego samego lub podobnych haseł na różnych witrynach. Atakujący użyją nazw użytkowników i haseł złamanych na jednej witrynie (Witryna A), aby próbować logować się na innych (Witryna B, Witryna C itd.). Ze względu na powszechność ponownego używania haseł skuteczność takich ataków jest bardzo wysoka, co może prowadzić do przejęcia kont na wielu platformach.
3.  **Kradzież tożsamości:** w połączeniu z innymi wyciekłymi informacjami (takimi jak imię, adres e-mail, numer telefonu) złamane hasła mogą pomóc atakującym zbudować bardziej kompletny profil użytkownika, umożliwiając głębszą kradzież tożsamości lub oszustwo.

### Kompleksowe strategie obrony

Aby maksymalnie zabezpieczyć hasła użytkowników, zarówno deweloperzy, jak i użytkownicy powinni stosować wielowarstwową strategię obrony:

**Dla deweloperów:**
1.  **Używaj współczesnych wolnych algorytmów skrótów:** porzuć szybkie algorytmy skrótów takie jak MD5 i SHA-1, a przejdź na bcrypt, scrypt lub Argon2.
2.  **Wymuszaj solowanie:** dbaj o to, aby dla każdego użytkownika generowana była unikalna, wystarczająco długa losowa wartość soli, zapisywana razem z wartością skrótu.
3.  **Dostosowuj liczbę iteracji i czynnik pracy:** regularnie oceniaj i koryguj liczbę iteracji lub czynnik pracy algorytmu skrótu na podstawie wydajności serwera i wymagań bezpieczeństwa, tak aby czas obliczeń pozostawał w akceptowalnym przedziale (na przykład około 200–500 milisekund na obliczenie skrótu).
4.  **Wdróż uwierzytelnianie wieloskładnikowe (MFA):** udostępnij użytkownikom opcje MFA, takie jak kody weryfikacyjne SMS, TOTP (na przykład Google Authenticator) czy klucze sprzętowe. Nawet jeśli hasła zostaną złamane, MFA skutecznie zapobiega nieautoryzowanym logowaniom.
5.  **Ograniczaj liczbę prób logowania:** zapobiegaj atakom siłowym i atakom credential stuffing.
6.  **Regularnie przeprowadzaj audyty bezpieczeństwa:** wykonuj na systemie skanowanie podatności i testy penetracyjne.

**Dla użytkowników:**
1.  **Używaj unikalnych i złożonych haseł:** ustawiaj dla każdej ważnej usługi online inne, wystarczająco długie i złożone hasła zawierające wielkie i małe litery, cyfry oraz symbole.
2.  **Włącz uwierzytelnianie wieloskładnikowe (MFA):** gdy witryna oferuje opcje MFA, koniecznie je włącz. To jeden z najskuteczniejszych sposobów zapobiegania kradzieży konta.
3.  **Korzystaj z menedżera haseł:** menedżery haseł pomagają generować i przechowywać złożone i unikalne hasła, znacząco zmniejszając ryzyko ponownego ich użycia.
4.  **Bądź ostrożny wobec ataków phishingowych:** nie klikaj podejrzanych odnośników i nie wprowadzaj haseł na nieznanych witrynach.

## Zapobieganie manipulacji — kolizje skrótów: dlaczego algorytm MD5 nie jest już wiarygodny?

MD5 początkowo powszechnie stosowano do weryfikowania integralności danych. Na przykład przy pobieraniu oprogramowania lub plików podawana była suma kontrolna MD5. Użytkownicy mogli obliczyć wartość MD5 pobranego pliku i porównać ją z oficjalną sumą kontrolną, aby potwierdzić, czy plik nie został zmieniony podczas przesyłania. Mechanizm ten opiera się na „odporności na kolizje" funkcji skrótu, czyli na fakcie, że znalezienie dwóch różnych danych wejściowych dających tę samą wartość skrótu jest ekstremalnie trudne.

Jednak właściwość ta została złamana w 2004 roku przez zespół chińskich kryptografów pod kierunkiem profesor Xiaoyun Wang, a następnie pojawiły się bardziej praktyczne ataki oparte na „kolidujących prefiksach".

### Zastosowanie skrótu MD5 w codziennym zapobieganiu manipulacji (i dlaczego zawiodło)

Weźmy typowy scenariusz: chcesz pobrać ważny plik, na przykład obraz systemu Linux o rozmiarze 1 GB (plik ISO), do instalacji systemu operacyjnego.

**Wcześniej (gdy MD5 uznawano za bezpieczne) proces zapobiegania manipulacji wyglądał tak:**

1.  **Oficjalne wydanie:** oficjalna strona dystrybucji Linuksa publikowała plik obrazu systemu i jednocześnie podawała jego wartość MD5 (często nazywaną sumą kontrolną MD5 lub MD5sum). Ta wartość MD5 była jak unikalny „odcisk palca" danego pliku.
    *   Na przykład oficjalna strona mogła podawać:
        *   `Linux_Distro_v1.0.iso`
        *   `MD5: 202cb962ac59075b964b07152d234b70` (To jest przykładowa wartość MD5)

2.  **Pobranie przez użytkownika:** pobierasz plik obrazu Linuksa o rozmiarze 1 GB z oficjalnej strony.

3.  **Weryfikacja przez użytkownika:** po zakończeniu pobierania zastanawiasz się, czy plik nie został zmieniony w trakcie pobierania (na przykład strona została włamana albo pobierałeś przez niezabezpieczone publiczne Wi-Fi, a plik został po drodze zmodyfikowany). Aby to sprawdzić, używasz narzędzia (na przykład polecenia `certutil -hashfile` w Windowsie albo polecenia `md5sum` w Linuksie/macOS), aby obliczyć wartość MD5 pobranego pliku.

4.  **Porównanie wyników:**
    *   Jeśli obliczona wartość MD5 **była dokładnie taka sama jak ta podana przez oficjalną stronę**, stwierdzałeś: „Świetnie! Mój pobrany plik jest kompletny i nikt go nie zmodyfikował; mogę go spokojnie używać.”
    *   Jeśli obliczona wartość MD5 **nie zgadzała się z tą podaną przez oficjalną stronę**, wiedziałeś: „O nie! Plik mógł zostać uszkodzony podczas pobierania albo zmodyfikowany złośliwie. Nie mogę go używać i muszę pobrać go ponownie lub znaleźć inne źródło.”

**Intencją tego procesu było dobre, opierał się na „efekcie lawinowym" i „odporności na kolizje" MD5:**
*   **Efekt lawinowy:** nawet jeśli zmieni się jeden bajt zawartości pliku, wartość MD5 zmieni się diametralnie.
*   **Odporność na kolizje (scenariusz idealny):** teoretycznie znalezienie dwóch różnych plików dających tę samą wartość MD5 jest ekstremalnie trudne, wręcz niemożliwe.

### Problem kolizji algorytmu MD5: dlaczego nie jest już bezpieczny?

Jednak „odporność na kolizje" MD5 została złamana w 2004 roku przez zespół chińskich kryptografów pod kierunkiem profesor Xiaoyun Wang. Oznacza to, że **atakujący mogą dziś stosunkowo łatwo skonstruować dwa zupełnie różne pliki dające tę samą wartość skrótu MD5 — czyli „kolizję".**

**Co to oznacza dla zapobiegania manipulacji?**

Wyobraź sobie atakującego, który chce, byś pobrał plik obrazu Linuksa zawierający wirusa, ale nie chce, byś go wykrył. Może to zrobić tak:

1.  **Przygotowanie złośliwego pliku:** atakujący najpierw zdobywa czysty plik obrazu Linuksa opublikowany przez oficjalne źródło.
2.  **Wytworzenie kolizji:** atakujący wykorzystuje podatność MD5 na kolizje, aby starannie przygotować **złośliwy plik obrazu Linuksa zawierający wirusa**. Ten złośliwy plik różni się treścią od oficjalnego czystego pliku, ale atakujący jest w stanie zapewnić, że wartość skrótu MD5 tego złośliwego pliku **jest dokładnie taka sama jak wartość skrótu MD5 oficjalnego czystego pliku!**
3.  **Podmiana pliku:** atakujący (na przykład przejmując kontrolę nad oficjalną stroną i podmieniając plik wskazywany przez link do pobrania albo wykonując atak typu „man-in-the-middle" na Twoim niezabezpieczonym połączeniu sieciowym i po cichu podmieniając plik podczas pobierania) zastępuje oficjalny czysty plik swoim przygotowanym złośliwym plikiem.
4.  **Oszustwo wobec użytkownika:** gdy pobierasz tak podmieniony złośliwy plik, postępujesz jak zwykle i obliczasz jego wartość MD5. Ponieważ atakujący starannie to zaplanował, obliczona wartość MD5 **idealnie zgadza się z wartością podaną przez oficjalną stronę!**
5.  **Konsekwencje:** błędnie wierzysz, że plik jest bezpieczny i nietknięty, a potem spokojnie instalujesz system operacyjny z wirusem, co prowadzi do zakażenia komputera, kradzieży danych, a nawet włączenia maszyny do botnetu.

**Krótko mówiąc, problem kolizji MD5 wygląda tak:** wcześniej każdy plik miał unikalny odcisk palca, a porównanie odcisków pozwalało potwierdzić, czy plik został podmieniony. Dziś jednak sprytny fałszerz może stworzyć dwa zupełnie różne pliki o **identycznych odciskach palców**. Jeśli sprawdzasz wyłącznie odcisk palca, nie odróżnisz oryginału od podrobka.

MD5 nie nadaje się zatem do zastosowań wymagających wysokiego poziomu bezpieczeństwa przy weryfikowaniu integralności danych i zapobieganiu manipulacji. Do takich zastosowań zdecydowanie zaleca się bezpieczniejsze algorytmy skrótów, takie jak SHA-256, SHA-3 czy BLAKE2, które są obecnie nadal uznawane za wystarczająco odporne na kolizje.
