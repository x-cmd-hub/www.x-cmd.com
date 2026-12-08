---
url: /pl/mod/tping/cookbook-2.md
---
# Serwer w chmurze nie odpowiada na ping? Obwiniaj „bunt kamer” z 2016 roku

Uruchamiasz serwer w chmurze, SSH działa, Nginx spokojnie obsługuje ruch, a z nawyku odpalaasz ping — nic. Pierwsza myśl: maszyna padła? Zakładasz zgłoszenie, grzebiesz w grupie bezpieczeństwa, dotykasz firewalla, a po obejściu całego stosu wreszcie uświadamiasz sobie: **dostawcy chmur domyślnie blokują ICMP. Twój ping nigdy by nie przeszedł.**

W niemal każdej domyślnej polityce bezpieczeństwa dostawców chmur przychodzący ICMP jest wyłączony. A powód sięga jednej ogólnointernetowej katastrofy, którą wywołały kamery internetowe.

## Dzień, w którym kamery powaliły internet

W październiku 2016 Dyn — duży amerykański dostawca DNS — padł ofiarą rekordowego ataku DDoS, który wyłączył Twittera, GitHuba, Reddita, Netflixa i długą listę innych. Źródłem ataku nie był botnet złożony z serwerów. Były to dziesiątki milionów podłączonych do internetu kamer rozrzuconych po całym świecie, zainfekowanych malware'em o nazwie Mirai, które zbiorowo „zbuntowały się” i rzuciły na Dyn falę ruchu ICMP i UDP, całkowicie zalewając usługę DNS.

W następstwie AWS, Alibaba Cloud i Tencent Cloud podjęły tę samą decyzję: **wtopić „blokowanie przychodzącego ICMP” w domyślną politykę bezpieczeństwa.**

## Osiągalność ICMP ≠ osiągalność usługi

`ping` opiera się na ICMP. Gdy dostawca chmur blokuje przychodzący ICMP, każdy ping jest odrzucany — nie dlatego, że Twój serwer padł, ale dlatego, że sam protokół sondowania został przechwycony.

Ale nawet gdyby ICMP nie był blokowany, `ping` i tak nie jest wiarygodnym sposobem sondowania serwera usługi. ICMP ma najniższy priorytet w stosie sieciowym — routery odrzucają go w pierwszej kolejności, gdy są przeciążone. Innymi słowy: nieudany ping nie oznacza, że usługa nie działa, a udany ping dowodzi jedynie, że warstwa sieciowa jest osiągalna. Nie mówi nic o warstwie usług.

Istnieje tylko jedno wiarygodne kryterium: **czy rzeczywiście da się nawiązać połączenie TCP?** Spróbuj wykonać handshake dla 22 (SSH), 80 (HTTP), 443 (HTTPS), 3306 (MySQL). Dopiero gdy wszystkie handshake zakończą się czysto, możesz mieć pewność, że port nasłuchuje, a usługa odpowiada.

Dokładnie to robi `x tping`. Używa TCP do wykonania handshake na docelowym porcie i mierzy opóźnienie handshake rzeczywistego portu usługi — bez instalowania nmap, bez Wiresharka.

## Odczytywaj prawdziwy stan serwera przez TCP

* **Sprawdzenie żywotności nowego serwera**: właśnie kupiłeś instancję w chmurze, SSH działa, ale ping nie — to budzi niepokój. Uruchom `x tping --bar my-server.com:22`, a wykres słupkowy pokaże w czasie rzeczywistym opóźnienie handshake na porcie SSH. Obserwuj, jak pulsują zielone słupki, a zrozumiesz: *maszyna żyje, ICMP został po prostu zablokowany.*
* **Porównanie opóźnień między węzłami**: Twoja usługa działa w Tokio i we Frankfurcie. Który węzeł jest bliżej? Uruchom `x tping --bar node-tokyo.com:443` i `x tping --bar node-frankfurt.com:443`, ustaw wykresy obok siebie, a szybszy węzeł od razu wyrzuci się z szeregu.
* **Obserwacja stabilności w dłuższym okresie**: podejrzewasz, że port sporadycznie się timeoutuje, i chcesz zebrać rozkład opóźnień w pewnym oknie czasowym. Uruchom `x tping --heatmap my-server.com:443` — mapa ciepła odsłoni wahania opóźnienia i pokaże dokładnie, które sekundy były niestabilne i jak długo to trwało.

---

Dostawcy chmur blokujący ICMP to już fakt, ale to nie odbiera Ci możliwości sondowania sieci. Kiedy następnym razem ping zawiedzie, nie skacz od razu do wniosku „serwer padł” — spróbuj `x tping <host>:<port>` i poczuj rzeczywisty port usługi przez TCP.
