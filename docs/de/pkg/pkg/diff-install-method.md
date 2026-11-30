---
url: /de/pkg/diff-install-method.md
---

# x-cmd pkg

## Die ursprüngliche Absicht hinter x-cmd pkg

1. Ehrlich gesagt wollte ich eigentlich keinen Paketmanager entwickeln, weil das eine viel zu große Aufgabe ist. Aber angesichts der Benutzerfreundlichkeit -- ein Modul muss leichtgewichtig auf den verschiedensten POSIX-Shells und in den verschiedensten Regionen reibungslos laufen, da kommt man am Erfinden des Rads nicht vorbei.
2. Das wichtigste Ziel von x-cmd pkg ist es, Module zu unterstützen -- die Entwicklungs-, Wartungs- und Testanforderungen, die durch die verschiedenen Module von x-cmd vertreten sind.
3. Auf Grundlage von 1 und 2 war das Ziel von pkg immer sehr klein (aus einer anderen Perspektive: sehr unspektakulär):
    - Ursprünglich war vorgesehen, nur die 20 meistgenutzten Pakete anzubieten, und auch 100 hätten uns gereicht.
    - Zunächst war geplant, nur Pakete anzubieten, die nach der xz-Komprimierung kleiner als 1MB waren; später wurde daraus 5MB, und schließlich haben wir uns widerwillig bis 30MB einverstanden.
4. Vom Anfang bis zum Ende sind wir jedoch der Ansicht, dass ein von x-cmd angebotenes Paket immer hochwertig sein muss und folgende Anforderungen erfüllen muss:
    - Alle sollten gleichzeitig Linux/Mac/Windows unterstützen (später kommen FreeBSD/OpenBSD/NetBSD dazu).
    - Die neueste Version bereitstellen -- die stärksten Funktionen nicht verpassen; mehrere stabile Versionen anbieten --, um den seltsamen Kombinationen gerecht zu werden, die in der Praxis beim Kunden vor Ort auftreten können.
    - Das Wichtigste: sicher, mit klarer Herkunft und verlässlich.
    - Wir bestehen darauf, zu jedem Paket eine Empfehlung zu schreiben und passende Beispiele zu liefern -- um die Hürde für den Einsatz neuer Pakete zu senken, damit du schneller loslegen kannst und gute Arbeiten glänzen können.
5. Inzwischen sind es 536, und es gibt immer noch eine ansehnliche todo-Liste:
    - Die Welt ist zu spannend und unsere Nutzer zu neugierig -- das ist mühsam, aber letztlich eine lohnende Sache, oder?
    - Allerdings sind die aktuellen Entwicklungsressourcen von x-cmd begrenzt. Daher kann in den einzelnen Schritten etwas schiefgehen; wenn dir etwas auffällt, reiche bitte ein [issue](https://github.com/x-cmd/x-cmd/issues) -- wir kümmern uns so schnell wie möglich darum.

## Was das x-cmd-pkg-System nicht tun wird

1. x-cmd/pkg wird keine Konfigurationsdateien bestehender Manager wie `.nvmrc` unterstützen:
    - Die Entwicklungskapazitäten sind begrenzt.
    - Wir haben festgestellt, dass asdf das gut abdeckt, also überlassen wir das asdf -- x-cmd liefert das asdf-Modul, eine Installation von asdf mit einem Klick (x-cmd löst die git-Abhängigkeit von asdf automatisch auf) und einige TUI-Verbesserungen, damit du asdf besser nutzen kannst.
2. x-cmd/pkg wird kein systemweiter Paketmanager:
    - Nach meinem Verständnis ist das Softwaresystem das wichtigste und zugleich arbeitsintensivste Stück einer Betriebssystem-Distribution -- am Ende brauchen die Nutzer schließlich den Wert, den die Software stiftet.
    - Eine ernsthafte Betriebssystem-Distribution unternimmt viele Tests rund um das Softwaresystem und zieht vielleicht sogar die passende Hardware in Betracht.
    - Viele dieser Überlegungen liegen definitiv jenseits der Möglichkeiten von x-cmd.
    - Diese Arbeit ist nicht der Kernwert von x-cmd -- x-cmd ist nur ein leichtgewichtiges, glückliches Skript-Elf, das dir hilft, die Kraft der Skripte in die Umgebung zu bringen, die du brauchst.
    - Deshalb haben wir von Anfang an überlegt, wie wir uns besser mit Paketmanagern wie apt/dnf/apk/brew/asdf/scoop/winget/choco verbinden und mit einigen Interaktionen und Modul-Verpackungen dafür sorgen können, dass sich ihr Verhalten möglichst einheitlich anfühlt.
3. x-cmd/pkg wird kein Desktop-Software-Manager:
    - Der Aufwand ist zu groß.
    - Neben dem System-Paketmanager gibt es ja auch noch flatpak/snap/appimage.

## So nutzen wir es -- als fleißiger Entwickler und zugleich als glücklicher Nutzer

1. Im Alltag nutze ich einfach `x jq`, `x yq`, `x tmux`, ohne nachzudenken; ich mache mir nie Gedanken darüber, ob die betreffende Software überhaupt installiert ist.
2. Wenn ich ein node-Projekt pflegen will, nehme ich `x nvm` oder `x asdf`.
3. Für häufig genutzte Software: mit `x install brew` installiere ich brew, oder `x install docker`, oder `x install sdkman`.
4. Unter Debian/Ubuntu suche ich bei einer Compiler-Toolchain oder systemnaher Software mit `x apt` das passende Programm heraus und bestätige die Installation mit einem Klick; für andere Systeme (RedHat-Familie oder Alpine-Familie) gilt dasselbe.
5. Mit `x scoop` oder `x asdf` entdecke ich neue Software.

## Drittanbieter wie asdf und scoop/choco sind gute Wahlen

1. [asdf](/de/mod/asdf.md) bringt eine große Zahl an Paketen aus der Community mit, wir haben gezählt, es sind nahezu 900. Das ist eine lebendige Community; x-cmd pkg verfolgt dagegen das Modell "Nutzer reichen Bedarf ein, x-cmd prüft und schreibt die Verpackung, dann wird sie integriert" -- das ist vergleichsweise konservativ und führt naturgemäß zu einer kleineren Zahl.
2. [scoop](/de/mod/scoop.md) bündelt Softwarepakete aus verschiedenen Bereichen unter Windows; noch wichtiger: Die meisten scoop-Programme lassen sich ohne Privilegien installieren und nutzen.
3. [choco](/de/mod/choco.md) ist der Paketmanager für Windows-Systeme. Er ist auch der erste Windows-Software-Manager, den ich benutzt habe. Er hat eine große Anzahl an Softwarepaketen.

## Systemweite Paketmanager

1. [apt](/de/mod/apt.md) ist der Paketmanager für Debian/Ubuntu-Systeme.
2. [pacman](/de/mod/pacman.md) ist der Paketmanager für Alpine-Systeme.
3. [dnf](/de/mod/dnf.md) ist der Paketmanager für Fedora-Systeme.
4. [apk](/de/mod/apk.md) ist der Paketmanager für Alpine-Systeme.
5. [brew](/de/mod/brew.md) ist der Paketmanager für Mac-Systeme.
6. [winget](/de/mod/winget.md) ist der Paketmanager für Windows-Systeme.
