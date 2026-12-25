---
url: /pt-pt/mod/dns/set.md
---
# x dns set

Definir servidores DNS (em todo o sistema por defeito; por alvo se for indicado um alvo)


::: tip Sem alvo: em todo o sistema.
macOS -&gt; scutil; Windows -&gt; todos os adaptadores físicos;

  Linux -&gt; fallback de 3 níveis: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

Com alvo: específico do alvo.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 detetados automaticamente. Requer privilégios de root (sudo).
:::


## Utilização

```sh
x dns set [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file` | Gravar diretamente em /etc/resolv.conf (apenas Linux; contorna o NetworkManager) |
| `--dry-run` | Apresentar os comandos que seriam executados, sem os executar |
| `--no-ipv4` | Ignorar servidores IPv4 |
| `--no-ipv6` | Ignorar servidores IPv6 |
