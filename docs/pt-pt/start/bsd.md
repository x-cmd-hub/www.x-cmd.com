---
url: /pt-pt/start/bsd.md
---

# BSD

🎯 Este documento descreve como instalar o `x-cmd` em sistemas `BSD` como `FreeBSD`, `OpenBSD` e `NetBSD`.

:::warning
O suporte do `x-cmd` aos sistemas `BSD` ainda está em desenvolvimento
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Situação: a instalação funciona, mas alguns módulos não funcionam corretamente.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Situação:
- É preciso resolver os problemas de descompactação do comando tar
- O OpenBSD usa ksh; por enquanto, não há suporte ao nível de biblioteca. O bash portátil é descarregado automaticamente e usado como runtime

## NetBSD

Situação: é preciso preparar o ambiente de desenvolvimento.

## Perguntas frequentes

:::details Instalação remota via SSH {open}
Se te ligares ao host de destino por ssh, podes usar o método de instalação remota por ssh.

O princípio básico é levar o pacote all-in-one de instalação do x-cmd para o diretório do utilizador do servidor remoto via scp e desencadear a extração e a configuração automática.
:::
