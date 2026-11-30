---
url: /es/mod/dns/set.md
---
# x dns set

Establecer servidores DNS (de todo el sistema por defecto; por objetivo si se indica un objetivo)


::: tip Sin objetivo: todo el sistema.
macOS -&gt; scutil; Windows -&gt; todos los adaptadores físicos;

  Linux -&gt; alternativa de 3 niveles: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

Con objetivo: específico del objetivo.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 detectados automáticamente. Requiere privilegios de root (sudo).
:::


## Uso

```sh
x dns set [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file` | Escribir directamente en /etc/resolv.conf (solo Linux; omite NetworkManager) |
| `--dry-run` | Mostrar los comandos que se ejecutarían, sin ejecutarlos |
| `--no-ipv4` | Omitir los servidores IPv4 |
| `--no-ipv6` | Omitir los servidores IPv6 |
