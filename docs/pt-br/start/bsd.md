---
url: /pt-br/start/bsd.md
---

# BSD

🎯 Este documento descreve como instalar o `x-cmd` em sistemas `BSD` como `FreeBSD`, `OpenBSD` e `NetBSD`.

:::warning
O suporte do `x-cmd` a sistemas `BSD` ainda está em desenvolvimento
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Situação: a instalação funciona, mas alguns módulos não se comportam direito.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Situação:
- Problemas de descompactação do comando tar precisam ser resolvidos
- O OpenBSD usa ksh; o suporte em nível de biblioteca não é oferecido por enquanto. Ele baixa automaticamente o bash portátil como runtime

## NetBSD

Situação: é preciso preparar o ambiente de desenvolvimento.

## Perguntas frequentes

:::details Instalação remota via SSH {open}
Se você se conecta ao host de destino por ssh, pode usar o método de instalação remota por ssh.

O princípio básico é levar o pacote de instalação all-in-one do x-cmd para o diretório de usuário do servidor remoto via scp, disparando a extração e a configuração automática.
:::
