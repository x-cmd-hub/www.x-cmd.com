---
url: /de/mod/asdf/cookbook-1.md
---

# x asdf - Mehrversions-Umgebungen mühelos meistern

Als CLI-Enthusiast ist dir das bestimmt schon begegnet: die Verwaltung verschiedener Sprach- und Werkzeugversionen über Projekte hinweg. Ruby, Node.js, Python, Java... Jedes Projekt kann eigene Versionsanforderungen haben. Manuelles Wechseln und Konfigurieren ist nicht nur mühsam, sondern auch fehleranfällig. Mit `x asdf` wird all das einfach!

`asdf` selbst ist ein leistungsfähiger, erweiterbarer Versionsverwalter, und das `asdf`-Modul von x-cmd baut darauf auf – sorgfältig verfeinert und verbessert, um dir ein flüssigeres, intuitiveres Kommandozeilenerlebnis zu geben. Schluss mit langen Befehlen und komplexer Konfiguration. Lass `x asdf` dein hilfreicher Begleiter für die Verwaltung von Entwicklungsumgebungen werden!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Interaktive Erkundung: Dein persönlicher Software-Manager

Wenn du `x asdf` zum ersten Mal startest, verhält es sich wie ein intelligenter Software-Manager. Falls `asdf` auf deinem System noch nicht installiert ist, fragt `x-cmd` nach und lädt es automatisch für dich herunter und installiert es.

```sh
x asdf
```

::: tip
Wenn du nur die Funktionen von `x asdf` kennenlernen willst, reicht es aus, `x asdf` auszuführen und die interaktive Oberfläche zu starten
:::

Ist alles bereit, zeigt `x asdf` dir eine aufgeräumte interaktive Oberfläche. Hier kannst du ganz leicht alle von `asdf` unterstützten Programme durchstöbern und mit der unscharfen Suche schnell das gewünschte Werkzeug finden. Ob du die neueste Node.js-Version oder ein bestimmtes Python installieren willst: mit den Pfeiltasten auswählen und Enter drücken – `x asdf` übernimmt die anschließende Installation und Konfiguration.

![x asdf](/de/image/mod/asdf.1_1.webp)

Diese interaktive Oberfläche befreit dich davon, mühsame Plugin-Namen und Versionsnummern auswendig lernen zu müssen. Verwalte deine Entwicklungswerkzeuge so leicht wie einen App-Store.

## Ein-Klick-Bereit: Installation und Wechsel leicht gemacht

Müde von den Einzelschritten `plugin add`, `install`, `global`? Der Befehl `use` in `x asdf` fasst all diese Schritte in einem zusammen! Du willst die neueste Version von `nodejs` auf deinem System installieren und global verwenden? Eine Zeile genügt:

```sh
x asdf use nodejs
```

`x asdf` übernimmt automatisch für dich:

1.  Das `nodejs`-Plugin für `asdf` hinzufügen.
2.  Die neueste stabile Version von `nodejs` installieren.
3.  Die neu installierte Version als globalen Standard setzen.

::: tip
Du kannst auch eine Versionsnummer angeben, etwa `x asdf use nodejs 18.17.0`
:::

Der ganze Ablauf läuft flüssig ab, sodass du dich auf den Code selbst konzentrieren kannst statt auf Feinheiten der Umgebungskonfiguration.

## Aufräumen: Deinstallieren ist genauso einfach

Wenn ein Werkzeug oder eine Version nicht mehr gebraucht wird, kann das Aufräumen genauso einfach sein. `x asdf` bietet den Befehl `unuse`, mit dem du angegebene Programme und das zugehörige `asdf`-Plugin mit einem Klick deinstallierst. Um beispielsweise das zuvor installierte `nodejs` zu entfernen:

```sh
x asdf unuse nodejs
```

`x asdf` entfernt sauber alle installierten Versionen von `nodejs` und löscht die zugehörigen `asdf`-Plugin-Informationen. Deine Entwicklungsumgebung sauber und aufgeräumt zu halten war noch nie einfacher.

## Präzise Kontrolle: Aktivieren und Deaktivieren

`asdf` verwaltet verschiedene Versionen von ausführbaren Dateien über das `shims`-Verzeichnis und Umgebungsvariablen. `x asdf` aktiviert `asdf` bei der ersten Nutzung automatisch für dich – damit werden die von `asdf` installierten Versionen bevorzugt vom System gefunden.

Manchmal möchtest du die Verwaltung durch `asdf` aber vorübergehend abschalten und die vom System voreingestellten oder anderweitig installierten Versionen verwenden. Dafür ist der Parameter `--deactivate` praktisch:

```sh
x asdf --deactivate
```

Nach der Ausführung wird der `shims`-Pfad von `asdf` aus der Umgebungsvariable `PATH` entfernt. Von `asdf` installierte Programme stehen in der aktuellen Terminal-Sitzung dann nicht mehr direkt zur Verfügung (außer du gibst den vollständigen Pfad an). Das gibt dir flexiblere Kontrolle über die Umgebung. Wenn du `asdf` wieder aktivieren willst, genügt `x asdf --activate`.

---

`x asdf` ist weit mehr als ein einfacher Wrapper um `asdf`. Mit seiner intelligenten interaktiven Oberfläche und den bequemen Befehlen `use` / `unuse` vereinfacht er die Komplexität der Mehrversions-Verwaltung erheblich. Ob erfahrener Entwickler oder Neueinsteiger in der Kommandozeile – `x asdf` hilft dir, deine Entwicklungswerkzeuge effizienter und eleganter zu verwalten. Öffne dein Terminal, tippe `x asdf` und starte jetzt deine effiziente Entwicklungsreise!
