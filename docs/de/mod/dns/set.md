---
url: /de/mod/dns/set.md
---
# x dns set

DNS-Server festlegen (standardmäßig systemweit; bei Angabe eines Ziels zielbezogen)


::: tip Ohne Ziel: systemweit.
macOS -&gt; scutil; Windows -&gt; alle physischen Adapter;

  Linux -&gt; dreistufiger Fallback: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

Mit Ziel: zielbezogen.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 werden automatisch erkannt. Erfordert Root-Rechte (sudo).
:::


## Verwendung

```sh
x dns set [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file` | Direkt nach /etc/resolv.conf schreiben (nur Linux; umgeht NetworkManager) |
| `--dry-run` | Die ausgeführten Befehle nur ausgeben, nicht ausführen |
| `--no-ipv4` | IPv4-Server überspringen |
| `--no-ipv6` | IPv6-Server überspringen |
