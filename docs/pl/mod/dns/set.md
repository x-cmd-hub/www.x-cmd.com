---
url: /pl/mod/dns/set.md
---
# x dns set

Ustawić serwery DNS (domyślnie dla całego systemu; dla konkretnego celu, jeśli cel podano)


::: tip Bez celu: dla całego systemu.
macOS -&gt; scutil; Windows -&gt; wszystkie karty fizyczne;

  Linux -&gt; trójstopniowy fallback: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

Z celem: dla konkretnego celu.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 wykrywane automatycznie. Wymaga uprawnień root (sudo).
:::


## Użycie

```sh
x dns set [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file` | Zapisz bezpośrednio do /etc/resolv.conf (tylko Linux; omija NetworkManager) |
| `--dry-run` | Wyświetla polecenia, które zostałyby wykonane, ale ich nie wykonuje |
| `--no-ipv4` | Pomiń serwery IPv4 |
| `--no-ipv6` | Pomiń serwery IPv6 |
