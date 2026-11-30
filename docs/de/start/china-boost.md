---
url: /de/start/china-boost.md
---

# Benutzererlebnis-Optimierung für China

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

Um das Nutzererlebnis innerhalb Chinas zu verbessern, wurde einiges getan:

::::ul
:::li Zweisprachige Unterstützung (Chinesisch/Englisch)
Neben den Logs gibt es für alle Hilfedokumente und Demonstrationen chinesische und englische Fassungen, die das Verstehen und die Nutzung erleichtern. Die Standardsprache wird automatisch anhand der Umgebungssprache umgestellt.

Zur Vereinfachung der Fehlersuche werden die Logs einheitlich auf Englisch erfasst. Da Lösungen mehrere Sprachen betreffen können, sorgt der englische Log dafür, dass du bei der Suche nach Problemlösungen umfassendere Treffer bekommst – unabhängig davon, in welcher Sprache du suchst: Du fügst einfach den englischen Log ein und verpasst so keine potenziellen Lösungen.
:::

:::li Beschleunigung durch China-Spiegelserver
Alle veröffentlichten Index-Metadatendateien werden gleichzeitig auch in China bereitgestellt, damit benötigte Ressourcen schneller heruntergeladen werden können.
:::

:::li Veröffentlichung von Binärpaketen für zwei Plattformen
Binärpakete werden international auf GitHub veröffentlicht und parallel auch im chinesischen Raum auf codeberg.org oder NPM – so können auch chinesische Nutzer von schnellen Downloads profitieren.
:::

:::li Bündelung und Bereitstellung von Ressourcen
Für neu verpackte externe Ressourcen, etwa [tldr](/de/mod/tldr.md), werden Spiegelserver für die China-Region bereitgestellt, um die Download-Geschwindigkeit weiter zu verbessern.
:::

:::li Komfortable Werkzeuge für Spiegelquellen und Proxys
Module wie [apt](/de/mod/apt.md), [apk](/de/mod/apk.md) und [brew](/de/mod/brew.md) bieten Spiegel-Unterbefehle an, mit denen sich inländische Spiegelquellen (etwa die Tsinghua-Quelle) einrichten lassen, ohne Konfigurationsdateien von Hand zu ändern – das vereinfacht den Vorgang. Zusätzlich können die Proxy-Unterbefehle in den Modulen problemlos anwendungsspezifische Proxys setzen.
:::
::::

## Wie prüfst du, ob die Erlebnis-Optimierung aktiviert ist?

Grundsätzlich wird <u>die Erlebnis-Optimierung während der X-CMD-Installation automatisch aktiviert, indem Netzwerk- und Umgebungskonfiguration erkannt werden</u>. Falls sie nicht aktiviert ist, kannst du sie mit den folgenden Methoden prüfen.

::::ul
:::li Spracheinstellungen
**Hilfedokumente, Dateninformationen und Vorschläge bevorzugen Chinesisch**: gesteuert vom `lang`-Modul

```sh
# Aktuelle bevorzugte Sprache anzeigen
x lang get
# Bevorzugte Sprache auf Chinesisch setzen
x lang use zh
```
:::

:::li Einstellungen der Download-Quelle
**X-CMD-Binärpakete, externe Informationen und Index-Quelldateien nutzen inländische Download-Spiegelserver**: gesteuert vom `websrc`-Modul

```sh
# Aktuelle Download-Quelle anzeigen
x websrc
# Download-Quelle auf den inländischen Spiegelserver setzen
x websrc use cn
```
:::
::::

## Wir arbeiten weiterhin daran

Manche Software greift in ihrem internen Code direkt auf Download-Quellen zu (etwa bei Terraform-Plugin-Downloads) und hat dabei Zugriffsprobleme. Das ließe sich durch Ändern des Quellcodes und erneutes Kompilieren oder durch systemweite Anpassungen von Zertifikaten und Weiterleitungen lösen – diese Eingriffe sind jedoch zu tiefgreifend und werden deshalb derzeit nicht umgesetzt.

Zum Beispiel hängt [asdf](/de/mod/asdf.md) an github. Neben dem Setzen des Proxys für die aktuelle Shell-Umgebung über `http_proxy` kannst du den Proxy von asdf auch mit dem Befehl `x asdf proxy set` setzen. Künftig wird x-cmd beim Aufruf von `x asdf` die Proxy-Konfigurationsdatei automatisch einlesen und asdf über den Proxy verwenden.

## Komm ins Gespräch

In der chinesischen Software-Lieferkette steckt noch viel Verbesserungspotenzial. Alle sind eingeladen, der WeChat-Gruppe beizutreten und mitzudiskutieren.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd-Nutzeraustausch</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">Scannen, um den Assistenten hinzuzufügen und die Verifizierung abzuschließen, um der x-cmd-Nutzergruppe beizutreten und Nutzungserfahrungen sowie bewährte Verfahren zu teilen</td>
            <td class="table-border-right">Das x-cmd-Abonnement veröffentlicht regelmäßig neue Artikel von der offiziellen x-cmd-Website</td>
        </tr>
    </tbody>
</table>
