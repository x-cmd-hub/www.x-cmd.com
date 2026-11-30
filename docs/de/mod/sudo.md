---
url: /de/mod/sudo.md
---
# x sudo

Wraps sudo/doas/su to run commands with elevated privileges while preserving

the user's PATH and environment variables in the privileged process.


::: tip Rückfallreihenfolge: bevorzugt sudo, dann doas, dann su.
Schlägt die sudo-Authentifizierung fehl, wird gefragt, ob mit su erneut versucht werden soll.
:::

::: tip su vs. sudo: su wird über `su <user> -s /bin/sh <script>` ausgeführt,
verlangt das root-Passwort (nicht das Passwort des Benutzers) und

wechselt standardmäßig zu root.

Mit --suuser einen Benutzer angeben; ohne Angabe ist es root.
:::

::: tip Warum x sudo statt einfachem sudo: z. B. hast du jq per `x env use jq` unter
HOME installiert, schlägt `sudo jq` mit "command not found" fehl, weil sudo den

PATH zurücksetzt. `x sudo jq` funktioniert, weil der PATH erhalten bleibt.

Gleiches gilt für jede unter HOME installierte Software (node, python usw.).
:::


## Beispiele

System-hosts-Datei mit root-Rechten bearbeiten

```sh
x sudo vim /etc/hosts
```

Paketindex aktualisieren (wählt automatisch sudo/doas/su)

```sh
x sudo apt update
```

Mit su als bestimmtem Benutzer ausführen

```sh
x sudo --suuser admin whoami
```

x-cmd-Befehl mit sudo ausführen (PATH bleibt erhalten)

```sh
x sudo hostname set myhost
```

## Verwendung

```sh
x sudo <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Befehl und Argumente, die mit erhöhten Rechten ausgeführt werden |
