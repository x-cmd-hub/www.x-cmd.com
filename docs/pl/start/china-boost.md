---
url: /pl/start/china-boost.md
---

# Optymalizacja środowiska użytkownika w Chinach

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

Aby zapewnić komfort użytkownikom w Chinach, wykonano ogromną pracę:

::::ul
:::li Dwujęzyczna obsługa chińsko-angielska
Oprócz logów wszystkie dokumenty pomocy i prezentacje są dostępne w wersji dwujęzycznej, chińsko-angielskiej, dla łatwego zrozumienia i użycia. Domyślny język przełącza się automatycznie na podstawie języka środowiska.

Dla ułatwienia diagnozowania logi są zapisywane wyłącznie po angielsku. Ponieważ rozwiązania mogą dotyczyć wielu języków, logi po angielsku sprawiają, że użytkownicy uzyskują bardziej kompletne wyniki wyszukiwania rozwiązań — niezależnie od tego, jakiego języka używają, wklejając angielskie logi, co pozwala nie przegapić potencjalnych rozwiązań.
:::

:::li Przyspieszenie dzięki mirrorom w Chinach
Wszystkie opublikowane pliki metadanych indeksów są równocześnie publikowane w Chinach, co zapewnia szybsze pobieranie potrzebnych zasobów.
:::

:::li Wydawanie pakietów binarnych na dwóch platformach
Pakiety binarne są publikowane na GitHubie na arenie międzynarodowej, a równocześnie publikowane w kraju na codeberg.org lub w NPM, dzięki czemu użytkownicy w Chinach również mogą korzystać z szybkiego pobierania.
:::

:::li Pakowanie i hostowanie zasobów
Dla przepakowanych zasobów zewnętrznych, takich jak [tldr](/pl/mod/tldr.md), udostępniamy mirrory dla regionu Chin, aby jeszcze bardziej poprawić szybkość pobierania.
:::

:::li Wygodne narzędzia konfiguracji źródeł mirror i proxy
Moduły takie jak [apt](/pl/mod/apt.md), [apk](/pl/mod/apk.md) czy [brew](/pl/mod/brew.md) udostępniają podpolecenia mirror do konfiguracji krajowych źródeł lustrzanych (na przykład źródła Tsinghua), bez potrzeby ręcznej edycji plików konfiguracyjnych — to upraszcza cały proces. Dodatkowo podpolecenia proxy w modułach pozwalają łatwo ustawić proxy dla konkretnych aplikacji.
:::
::::

## Jak sprawdzić, czy optymalizacja środowiska jest włączona?

Zazwyczaj <u>optymalizacja środowiska jest włączana automatycznie podczas instalacji X-CMD, na podstawie wykrytych ustawień sieciowych i bieżącej konfiguracji środowiska</u>. Jeśli nie jest włączona, można to sprawdzić następującymi sposobami.

::::ul
:::li Ustawienia języka
**Dokumenty pomocy, informacje o danych i pozycje podpowiedzi preferują język chiński**: napędzane modułem `lang`

```sh
# Pokaż aktualnie preferowany język
x lang get
# Ustaw preferowany język na chiński
x lang use zh
```
:::

:::li Ustawienia źródła pobierania
**Pakiety binarne X-CMD, informacje zewnętrzne i pliki źródłowe indeksów korzystają z krajowych mirrorów pobierania**: napędzane modułem `websrc`

```sh
# Pokaż aktualne źródło pobierania
x websrc
# Ustaw źródło pobierania na krajowy mirror
x websrc use cn
```
:::
::::

## Wciąż pracujemy

Niektóre programy mają w kodzie wewnętrznym adresy źródeł pobierania (na przykład pobieranie wtyczek Terraform), do których dostęp może być utrudniony. Można to rozwiązać, modyfikując kod źródłowy i rekompilując albo wprowadzając zmiany na poziomie systemu w certyfikatach i przekierowaniach, ale metody te są zbyt inwazyjne, więc obecnie ich nie stosujemy.

Na przykład [asdf](/pl/mod/asdf.md) zależy od githuba. Oprócz ustawienia proxy dla bieżącego środowiska shella przez `http_proxy` użytkownicy mogą użyć polecenia `x asdf proxy set`, aby ustawić proxy dla asdf. W przyszłości, gdy użytkownik użyje `x asdf`, x-cmd automatycznie odczyta plik konfiguracji proxy i poprowadzi asdf przez proxy.

## Zapraszamy do kontaktu

W łańcuchu dostaw oprogramowania w Chinach wciąż jest wiele do poprawy. Każdy może dołączyć do grupy na WeChat i wziąć udział w dyskusjach.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">Społeczność użytkowników x-cmd</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">Zeskanuj kod, aby dodać asystenta, i przejdź weryfikację, aby dołączyć do grupy użytkowników x-cmd, gdzie dzielimy się doświadczeniami i najlepszymi praktykami</td>
            <td class="table-border-right">Konto subskrypcji x-cmd, regularnie publikujące nowe artykuły z oficjalnej strony x-cmd</td>
        </tr>
    </tbody>
</table>
