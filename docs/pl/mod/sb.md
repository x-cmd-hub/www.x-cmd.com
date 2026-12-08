---
url: /pl/mod/sb.md
---
# x sb

`x sb` to wieloplatformowy runner piaskownicy, który wykonuje polecenia z minimalnymi uprawnieniami.

Obsługuje kontrolę uprawnień w stylu Deno, taką jak `--net` w celu włączenia dostępu do sieci, `--tty` w celu zezwolenia na dostęp do TTY oraz `--pwd` w celu zezwolenia na dostęp do bieżącego katalogu itd.



W systemie macOS korzysta z `sandbox-exec` z dynamicznie generowanymi profilami;

w systemie Linux stosuje ograniczenia w stylu pledge;

w nieobsługiwanych systemach uruchomienie można wymusić za pomocą `___X_CMD_SB_RUN_ANYWAY=1`.



Idealne do zabezpieczania skryptów i narzędzi w lekkich środowiskach z ograniczonymi uprawnieniami, bez potrzeby pełnych kontenerów.

## Przykłady

Zablokuj dostęp przez curl

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Zezwól na dostęp do zapisu w katalogu "./tmp". Polecenie `touch /tmp/test.txt` powinno się powieść

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

Dostęp do katalogu domowego. Polecenie `ls ~` powinno się powieść

```sh
x sb --home ls ~
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x sb airrun](/pl/mod/sb/airrun.md) | Zapewnia szeroki dostęp do zasobów lokalnych (np. systemu plików, TTY), jednocześnie zabraniając dostępu do sieci |
| [x sb editrun](/pl/mod/sb/editrun.md) | Umożliwia operacje modyfikujące wskazane katalogi lub pliki (np. tworzenie, zapisywanie lub usuwanie plików) |
| [x sb stdiorun](/pl/mod/sb/stdiorun.md) | Zapewnia silnie ograniczone środowisko piaskownicy, zabraniając modyfikacji systemu plików i dostępu do sieci |
