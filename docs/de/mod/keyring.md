---
url: /de/mod/keyring.md
---
# x keyring

Systemweit verschlüsselte lokale Notiz: Schlüssel / Anmeldedaten / kritische Infos (API-Tokens / SSH-Private-Keys / DB-Passwörter / TLS-Zertifikate / Dienstkonten / alle vertraulichen Daten, die Sie nicht im Klartext ablegen wollen) im nativen verschlüsselten Anmeldeinformationsspeicher des Systems (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager) ablegen, geschützt durch Systemsicherheit, Verschlüsselung auf dem lokalen Datenträger. Über Shells und Sitzungen hinweg nutzbar, ohne .env-Dateien und ohne Shell-History. Namespace standardmäßig x-cmd-&lt;UID&gt;. Für Authentifizierung pro Zugriff / Netzwerkfreigabe / Geräteübergreifende Synchronisierung op/bw/vault verwenden.


::: tip
Anwendungsbereich: lokal + systemweite Verschlüsselung + Speicherung auf Datenträger = kleine verschlüsselte Notiz. Passt: alles, was Sie nicht im Klartext ablegen wollen — API-Tokens / SSH-Private-Keys / DB-Passwörter / Wiederherstellungscodes / TLS-Client-Zertifikate / Dienstkonten. Passt nicht: Authentifizierung pro Zugriff / Netzwerkfreigabe (`op/bw/vault`) / geräteübergreifende Synchronisierung (iCloud Keychain über `cget/cset/cls` oder ein anderes Werkzeug).
:::

::: tip
UID-Namespace: `--ns` ist standardmäßig x-cmd-&lt;UID&gt;. Skripte mit derselben UID überschreiben sich gegenseitig (der letzte Schreibvorgang gewinnt). Für unabhängige Ablagen jedem ein eigenes `--ns` geben (z. B. `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
`set`-Eingabe: `printf '%s' "$pw" | x keyring set ...` empfehlen (`echo` vermeiden, erzeugt einen abschließenden Zeilenumbruch), oder stille tty-Abfrage. Leeres Passwort wird abgelehnt.
:::

::: tip
Skripte mit derselben UID können alle Ihre Einträge auslesen: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. x keyring blockiert diese Ebene nicht — das OS-Modell ist überall gleich. Kritische Einträge gehören nicht in den OS-Keychain; für wirklich sensible Daten op/bw/vault verwenden.
:::

::: tip
`lock` / `unlock` ist nur unter macOS eine echte Sperre; andere OS werden von Daemon / Anmeldesitzung verwaltet, es gibt keine CLI. **Der Kernablauf ist die Verschlüsselung auf dem Datenträger; lock/unlock ist optional.**
:::


## Beispiele

Speichern: Token / privaten Schlüssel / kritische Infos in den Keychain-Eintrag (github, alice) schreiben

```sh
x keyring set github alice
```

Abrufen: $(x keyring get github alice) liest das Geheimnis in einem Skript direkt aus

```sh
x keyring get github alice
```

Skriptgesteuert: Passwort über stdin leiten, um Klartext im Shell-Verlauf zu vermeiden

```sh
printf '%s' "$pw" | x keyring set github alice
```

Prüfen: auflisten, welche Einträge ich gespeichert habe

```sh
x keyring ls
```

Optional: echtes Keychain-Lock unter macOS; Linux / Windows werden vom Daemon verwaltet, daher No-op + Hinweis

```sh
x keyring lock
```

iCloud-Keychain (macOS): wie `set`, aber mit Apple-Geräten synchronisiert

```sh
x keyring cset github alice
```

Backend-Wechsel: unter Linux SecretService / KWallet, unter macOS Keychain

```sh
x keyring backend set secret_service
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x keyring get](/de/mod/keyring/get.md) | Ein bereits gespeichertes Passwort aus dem Keychain holen |
| [x keyring get_](/de/mod/keyring/get_.md) | Skriptfreundliches get — schreibt in eine Variable; für bytegenaues Round-Trip in Skripten |
| [x keyring set](/de/mod/keyring/set.md) | Ein Passwort in den Keychain schreiben; namespace-Standard ist x-cmd-&lt;UID&gt;. Passwort über stdin leiten (oder über stille tty-Abfrage) |
| [x keyring ls](/de/mod/keyring/ls.md) | Einträge auflisten (standardmäßig nur eigene UID); Ausgabe ist service&lt;TAB&gt;namespace |
| [x keyring rm](/de/mod/keyring/rm.md) | Einen Eintrag löschen |
| [x keyring lock](/de/mod/keyring/lock.md) | Optional, unter macOS echte Sperre; andere OS no-op + Hinweis |
| [x keyring unlock](/de/mod/keyring/unlock.md) | Optional, unter macOS echte Entsperrung; andere OS no-op + Hinweis (daemon-verwaltet) |
| [x keyring cget](/de/mod/keyring/cget.md) | iCloud-Keychain-Get (nur macOS; `c` = cloud) — umgeht die Login-Keychain und synchronisiert über Apple-Geräte |
| [x keyring cget_](/de/mod/keyring/cget_.md) | Skriptfreundliches cget — iCloud-Keychain-Get in eine Variable; für bytegenaues Round-Trip in Skripten |
| [x keyring cset](/de/mod/keyring/cset.md) | iCloud-Keychain-Set (nur macOS) — mit Apple-Geräten synchronisiert |
| [x keyring cls](/de/mod/keyring/cls.md) | iCloud-Keychain-Auflistung (nur macOS) |
| [x keyring crm](/de/mod/keyring/crm.md) | iCloud-Keychain-Löschung (nur macOS) |
| [x keyring backend](/de/mod/keyring/backend.md) | OS-Backend wechseln oder abfragen (keychain / secret_service / kwallet / windows / null) |
