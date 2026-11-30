---
url: /de/mod/hash.md
---
# x hash

Berechnet kryptografische Hash-Prüfsummen für Dateien oder stdin-Eingaben.

Unterstützt die Algorithmen MD5, SHA1, SHA256, SHA384 und SHA512.

Erkennt automatisch verfügbare Systemwerkzeuge (md5sum, sha1sum, shasum usw.)

und greift nötigenfalls auf die cosmo-Werkzeuge zurück.



Die Dateiintegrität kann mit assert (mit Ausgabe) oder match (still, für Skripte) geprüft werden.


::: tip Unterstützte Algorithmen:
- md5: 32 Hexadezimalzeichen (128 Bit)
- sha1: 40 Hexadezimalzeichen (160 Bit)
- sha256: 64 Hexadezimalzeichen (256 Bit)
- sha384: 96 Hexadezimalzeichen (384 Bit)
- sha512: 128 Hexadezimalzeichen (512 Bit)



Verwende "assert" für eine lesbare Verifizierungsausgabe.

Verwende "match" für Skripte (gibt 0/1/2 zurück, ohne Ausgabe).

"verify" ist ein Alias für "assert".
:::


## Beispiele

Beispiel: SHA1-Hash von file.txt berechnen

```sh
x hash file.txt
```

Beispiel: MD5-Hash der Datei berechnen

```sh
x hash md5 file.txt
```

Beispiel: SHA1-Hash der Datei berechnen

```sh
x hash sha1 file.txt
```

Beispiel: SHA256-Hash der Datei berechnen

```sh
x hash sha256 file.txt
```

Beispiel: SHA384-Hash der Datei berechnen

```sh
x hash sha384 file.txt
```

Beispiel: SHA512-Hash der Datei berechnen

```sh
x hash sha512 file.txt
```

Beispiel: Alle Hashtypen (MD5/SHA1/SHA256/SHA384/SHA512) für die Datei ausgeben

```sh
x hash info file.txt
```

Beispiel: Hash von Text über eine Pipe berechnen

```sh
echo "hello" | x hash
```

Beispiel: SHA256 einer Zeichenkette ohne Zeilenumbruch berechnen

```sh
echo -n "password" | x hash sha256
```

Beispiel: MD5 für mehrere .txt-Dateien berechnen

```sh
x hash md5 *.txt
```

Beispiel: SHA256 für mehrere Dateitypen berechnen

```sh
x hash sha256 *.py *.sh
```

Beispiel: MD5-Hash der Datei prüfen (zeigt Übereinstimmungs-/Abweichungsmeldung)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

Beispiel: Dateihash prüfen (Alias für assert)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

Beispiel: Dateihash still vergleichen (gibt 0 bei Übereinstimmung, 1 bei Abweichung zurück, für Skripte)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

Beispiel: Prüfen, ob sich der Dateihash gegenüber dem erwarteten geändert hat

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

Beispiel: Integrität einer heruntergeladenen ISO-Datei prüfen

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

Beispiel: cosmo-Hash-Werkzeuge für höhere Geschwindigkeit installieren

```sh
x hash speedup
```

Beispiel: Hash einer Systemdatei für die Prüfung berechnen

```sh
x hash md5 /etc/passwd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hash md5](/de/mod/hash/md5.md) | MD5-Hashsumme berechnen (128 Bit, 32 Hexadezimalzeichen) |
| [x hash sha1](/de/mod/hash/sha1.md) | SHA1-Hashsumme berechnen (160 Bit, 40 Hexadezimalzeichen) |
| [x hash sha256](/de/mod/hash/sha256.md) | SHA256-Hashsumme berechnen (256 Bit, 64 Hexadezimalzeichen) |
| [x hash sha384](/de/mod/hash/sha384.md) | SHA384-Hashsumme berechnen (384 Bit, 96 Hexadezimalzeichen) |
| [x hash sha512](/de/mod/hash/sha512.md) | SHA512-Hashsumme berechnen (512 Bit, 128 Hexadezimalzeichen) |
| [x hash info](/de/mod/hash/info.md) | Alle Hashtypen (MD5, SHA1, SHA256, SHA384, SHA512) für die Datei ausgeben |
| [x hash assert](/de/mod/hash/assert.md) | Dateihash gegen den erwarteten Wert prüfen (Algorithmus wird anhand der Länge automatisch erkannt). Übereinstimmung/Abweichung wird über die Protokollausgabe angezeigt. Gibt 0 bei Übereinstimmung und 1 bei Abweichung zurück. "verify" ist ein Alias für "assert". |
| [x hash match](/de/mod/hash/match.md) | Dateihash still gegen den erwarteten Wert vergleichen (für Skripte). Gibt 0 bei Übereinstimmung, 1 bei Abweichung und 2 bei unbekanntem Algorithmus zurück. Ohne Ausgabe. |
| [x hash speedup](/de/mod/hash/speedup.md) | cosmo-Hash-Werkzeuge für höhere Geschwindigkeit installieren |
