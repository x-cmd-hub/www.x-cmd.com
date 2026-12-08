---
url: /pl/mod/free/cookbook-5.md
---

# Dlaczego statystyki pamięci w ps i top są zawsze niedokładne? x free daje odpowiedź w postaci PSS

Mogłeś to zauważyć: łączna pamięć wszystkich procesów sumuje się do kilkukrotności rzeczywistej ilości RAM. To wrodzona wada metody rozliczania RSS (Resident Set Size), którą domyślnie stosują `ps` i `top`.

x free domyślnie używa PSS do liczenia pamięci procesów, omijając tę pułapkę.

## PSS vs RSS

- **RSS**: podwójnie liczy pamięć współdzieloną, co zawyża wyniki
- **PSS**: dzieli pamięć proporcjonalnie, zbliżając się do rzeczywistej wartości

## Przykład z PostgreSQL

![x free](/pl/image/mod/free.1_2.webp)

Weźmy PostgreSQL. Ta baza danych mocno opiera się na pamięci współdzielonej — jedno zapytanie do tabeli lub trafienie w cache może angażować kilkadziesiąt procesów, które równocześnie czytają i zapisują ten sam obszar pamięci.

W ps możesz zobaczyć, że RSS wszystkich procesów postgres sumuje się do 413 MB, a x free raportuje zaledwie 112 MB przy użyciu PSS.

Powód jest taki, że RSS podwójnie liczy segmenty pamięci współdzielonej. Każdy proces postgres wlicza tę pamięć do własnego RSS, więc suma jest zawyżona niemal czterokrotnie. W rozliczeniu PSS w x free pamięć współdzielona jest dzielona proporcjonalnie między procesy, które jej używają — 413 MB w RSS staje się około 112 MB w PSS, znacznie bliżej rzeczywistego zużycia pamięci fizycznej.

Kiedy więc widzisz „w maszynie zostało trochę RAM, a łączna pamięć procesów sięga sufitu", możesz obstawiać, że winien jest RSS.

## Najczęściej zadawane pytania

### Q: Dlaczego łączna pamięć procesów znacznie przekracza rzeczywistą ilość RAM?

To wrodzona wada RSS. RSS liczy faktycznie zamieszkaną pamięć każdego procesu, ale biblioteki współdzielone i segmenty pamięci współdzielonej są liczone ponownie dla każdego procesu, który ich używa. Weźmy bibliotekę współdzieloną o wielkości 50 MB wczytaną przez 4 procesy — RSS policzy ją jako 200 MB. PSS dzieli pamięć współdzieloną proporcjonalnie, licząc ją łącznie jako 50 MB (12,5 MB na proces), a suma PSS wszystkich procesów równa się rzeczywistej pamięci fizycznej.

### Q: Dlaczego PostgreSQL jest szczególnie mocno dotknięty?

PostgreSQL intensywnie korzysta z pamięci współdzielonej — dane tabel, bufory i indeksy żyją we wspólnych obszarach. Im więcej procesów jest zaangażowanych, tym częściej RSS podwójnie liczy tę samą pamięć, co wyostrza błąd. PSS daje ci dokładny obraz.

### Q: Kiedy powinienem patrzeć na PSS zamiast na RSS?

Gdy podejrzewasz, że maszyna przeżywa niedobór pamięci, ale nie widzisz wyraźnego pożeracza pamięci, albo gdy chcesz precyzyjnie przeanalizować rzeczywisty obrys konkretnego procesu — przełącz się na x free, a pokaże ci dokładniejszą liczbę.
