---
url: /de/mod/termux.md
---
# x termux

Umfassendes Termux-Dienstprogramm für Android. Funktionen umfassen:
- Paketverwaltung (pkg-Wrapper)
- Systemeigenschaften-Anzeige (getprop-Wrapper)
- Termux:API-Integration (SMS, Akku, Lautstärke usw.)
- PRoot-Distributionsverwaltung (Linux-Distributionen ohne Root ausführen)



Hinweis: Termux:API-Funktionen erfordern die Installation der Termux:API-App und des Pakets termux-api.


::: tip Kurzbefehle:
- m = x termux (Standardalias)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Beispiele

Im termux-Umgebung verwendet x-cmd standardmäßig m als Abkürzung für x termux; m ist der erste Buchstabe des Wortes machine

```sh
m
```

Die Ubuntu-Distribution installieren

```sh
x termux pd install ubuntu
```

bash in der Ubuntu-Distribution ausführen

```sh
x termux prun ubuntu bash
```

SMS-Inhalte lesen und auflisten

```sh
x termux sms ls
```

Eine SMS senden

```sh
x termux sms send -n <telephone number> <content>
```

Den eingegebenen Text vorlesen

```sh
x termux say <read content>
```

Lässt das Gerät für eine angegebene Dauer in Millisekunden vibrieren (Standard: 200 ms).

```sh
x termux vibrate <number>
```

Im termux-Umgebung verwendet x-cmd standardmäßig m als Abkürzung für x termux; m ist der erste Buchstabe des Wortes machine

```sh
m
```

Die Ubuntu-Distribution installieren

```sh
x termux pd install ubuntu
```

bash in der Ubuntu-Distribution ausführen

```sh
x termux prun ubuntu bash
```

SMS-Inhalte lesen und auflisten

```sh
x termux sms ls
```

Eine SMS senden

```sh
x termux sms send -n <telephone number> <content>
```

Den eingegebenen Text vorlesen

```sh
x termux say <read content>
```

Lässt das Gerät für eine angegebene Dauer in Millisekunden vibrieren (Standard: 200 ms).

```sh
x termux vibrate <number>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x termux pkg](/de/mod/termux/pkg.md) | Eine erweiterte Version des Termux-Befehls pkg. |
| [x termux info](/de/mod/termux/info.md) | Gibt termux-bezogene Informationen aus, formatiert anhand der Ausgabe von termux-info. |
| [x termux prop](/de/mod/termux/prop.md) | Gibt detaillierte Termux-Systemeigenschaften (nahezu tausend Einträge) aus, formatiert anhand der Ausgabe von getprop. |
| [x termux vibrate](/de/mod/termux/vibrate.md) | Lässt das Gerät für eine angegebene Dauer in Millisekunden vibrieren (Standard: 200 ms). |
| [x termux change-repo](/de/mod/termux/change-repo.md) | Ändert den Termux-Softwarequellen-Spiegelserver, um Paketdownloads zu beschleunigen oder Verbindungsprobleme zu lösen. |
| [x termux say](/de/mod/termux/say.md) | Ruft die System-Sprachsynthese auf, um den angegebenen Text vorzulesen. |
| [x termux battery](/de/mod/termux/battery.md) | Akkustatus anzeigen |
| [x termux sms](/de/mod/termux/sms.md) | Verwaltung von SMS auf dem Mobilgerät. |
| [x termux vol](/de/mod/termux/vol.md) | Ruft die Lautstärkeebene des Android-Geräts ab oder legt sie fest (z. B. Medien-, Gesprächslautstärke usw.). |
| [x termux open](/de/mod/termux/open.md) | Öffnet Dateien oder Netzwerk-Links. Beachten Sie, dass der Dateimanager bzw. Browser nur geöffnet und die zugehörigen Ressourcen nur angezeigt werden können, wenn Sie Termux verwenden. |
| [x termux browse](/de/mod/termux/browse.md) | Öffnet Netzwerk-Links. Beachten Sie, dass der Browser geöffnet und die Seite aufgerufen werden kann, wenn Sie ihn in Termux verwenden. |
| [x termux prepare](/de/mod/termux/prepare.md) | Installiert die nötigen Pakete für einen besseren Betrieb von x-cmd unter Termux |
| [x termux proot](/de/mod/termux/proot.md) | Benutzerspace-Implementierung von `chroot`, die es unprivilegierten Benutzern ermöglicht, Linux-Distributionen oder isolierte Dateisysteme in Termux auszuführen. |
| [x termux proot-distro](/de/mod/termux/proot-distro.md) | Ein PRoot-basierter Linux-Distributionsmanager für Termux, der die einfache Installation und den Start von Distributionen wie Ubuntu und Debian ermöglicht. |
| [x termux alpine](/de/mod/termux/alpine.md) | Alpine Linux Distribution, Kurzform für 'x termux alp' |
| [x termux archlinux](/de/mod/termux/archlinux.md) | Arch Linux Distribution, Kurzform für 'x termux arch' |
| [x termux debian](/de/mod/termux/debian.md) | Debian Linux Distribution, Kurzform für 'x termux deb' |
| [x termux fedora](/de/mod/termux/fedora.md) | Fedora Linux Distribution, Kurzform für 'x termux fed' |
| [x termux ubuntu](/de/mod/termux/ubuntu.md) | Ubuntu Linux Distribution, Kurzform für 'x termux ubu' |
| [x termux suse](/de/mod/termux/suse.md) | SUSE Linux Distribution, Kurzform für 'x termux suse' |
| [x termux prun](/de/mod/termux/prun.md) | Führt einen Befehl in der angegebenen Distribution aus, entspricht `x termux pd run`. |
