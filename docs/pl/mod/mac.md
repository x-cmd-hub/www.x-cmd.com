---
url: /pl/mod/mac.md
---
# x mac

Moduł Mac to zestaw praktycznych narzędzi stworzonych specjalnie dla użytkowników macOS. Jego celem jest ułatwienie automatyzacji zadań za pomocą skryptów lub zdalnego zarządzania Macem.

## Przykłady

Użyj odcisku palca (touchid) do weryfikacji sudo i w razie niepowodzenia wróć do weryfikacji hasłem

```sh
x mac tidsudo enable
```

Otwórz claudecode, zablokuj dostęp do: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Włącz funkcję aliasu; jeśli nie podano parametru, wartością domyślną jest m i od tej pory możesz używać m zamiast x mac

```sh
x mac alias enable
```

Wyświetl informacje o systemie

```sh
x mac info
```

Pobierz informacje o baterii

```sh
x mac b
```

Ustaw głośność wyjściową na 24%

```sh
x mac vol set 24
```

Przetestuj jakość sieci

```sh
x mac net test
```

Blokada ekranu pulpitu

```sh
x mac lock
```

Przejście w tryb uśpienia

```sh
x mac sleep
```

Po zignorowaniu ostrzeżeń komputer został wymuszony do wyłączenia

```sh
x mac shutdown -y
```

Opróżnij kosz

```sh
x mac trash empty
```

Pokaż listę dysków

```sh
x mac disk ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac info](/pl/mod/mac/info.md) | Wyświetl informacje o systemie |
| [x mac mem](/pl/mod/mac/mem.md) | Wyświetl zużycie pamięci systemu (na podstawie vm_stat) |
| [x mac battery](/pl/mod/mac/battery.md) | Pobierz informacje o baterii |
| [x mac alias](/pl/mod/mac/alias.md) | Ustaw alias dla polecenia `x mac` |
| [x mac note](/pl/mod/mac/note.md) | Interfejs wiersza poleceń dla Apple Notes |
| [x mac re](/pl/mod/mac/re.md) | Interfejs wiersza poleceń do zarządzania przypomnieniami Apple |
| [x mac lock](/pl/mod/mac/lock.md) | Blokada ekranu pulpitu |
| [x mac screensave](/pl/mod/mac/screensave.md) | Włącz wygaszacz ekranu |
| [x mac sleep](/pl/mod/mac/sleep.md) | Przechodzenie w tryb uśpienia |
| [x mac restart](/pl/mod/mac/restart.md) | Ponowne uruchamianie systemu |
| [x mac logout](/pl/mod/mac/logout.md) | Wyloguj bieżącego użytkownika |
| [x mac shutdown](/pl/mod/mac/shutdown.md) | Zamykanie systemu |
| [x mac sysctl](/pl/mod/mac/sysctl.md) | Szybki interaktywny dostęp do danych sysctl |
| [x mac vol](/pl/mod/mac/vol.md) | Zarządzaj głośnością wyjścia |
| [x mac disk](/pl/mod/mac/disk.md) | Zarządzanie dyskami |
| [x mac bluetooth](/pl/mod/mac/bluetooth.md) | Zarządzanie Bluetooth |
| [x mac proxy](/pl/mod/mac/proxy.md) | Zarządzaj ustawieniami proxy sieci Wi-Fi. Skrót do 'x mac wifi proxy'. |
| [x mac wifi](/pl/mod/mac/wifi.md) | Zarządzanie Wi-Fi |
| [x mac net](/pl/mod/mac/net.md) | Zarządzanie siecią |
| [x mac sshd](/pl/mod/mac/sshd.md) | Zarządzaj serwerem OpenSSH |
| [x mac fw](/pl/mod/mac/fw.md) | Zarządzaj zaporą sieciową |
| [x mac ntp](/pl/mod/mac/ntp.md) | Zarządzaj ustawieniami Network Time Protocol (NTP) |
| [x mac airdrop](/pl/mod/mac/airdrop.md) | Zarządzaj AirDrop |
| [x mac vpn](/pl/mod/mac/vpn.md) | Zarządzaj połączeniami VPN |
| [x mac dock](/pl/mod/mac/dock.md) | Zarządzanie Dockiem |
| [x mac wallpaper](/pl/mod/mac/wallpaper.md) | Zarządzanie tapetą pulpitu |
| [x mac launchpad](/pl/mod/mac/launchpad.md) | Zarządzanie interfejsem Launchpada |
| [x mac appid](/pl/mod/mac/appid.md) | Wymień wszystkie aplikacje zainstalowane w katalogu /Applications wraz z ich App ID |
| [x mac trash](/pl/mod/mac/trash.md) | Zarządzanie koszem |
| [x mac as](/pl/mod/mac/as.md) | Zarządzanie Mac App Store |
| [x mac tidsudo](/pl/mod/mac/tidsudo.md) | Zarządzanie obsługą TouchID dla uwierzytelniania sudo |
| [x mac systemsetup](/pl/mod/mac/systemsetup.md) | Ustawienia systemowe |
| [x mac name](/pl/mod/mac/name.md) | Zarządzanie nazwami urządzeń |
| [x mac lang](/pl/mod/mac/lang.md) | Zarządzanie ustawieniami języka systemowego |
| [x mac sandbox](/pl/mod/mac/sandbox.md) | Sandbox, nakładka na macOS sandbox-exec; użytkownicy mogą teraz używać `-0|-1|-3|-5|-9` do ustawiania podstawowych uprawnień oraz dodawania i usuwania uprawnień. |
