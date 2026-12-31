---
url: /pt-br/start/linux.md
---

# Linux e macOS

🎯 Este documento descreve como instalar o `x-cmd` em sistemas `MacOS` e em distribuições Linux como `Ubuntu`, `Debian`, `Fedora` e `Alpine`.

Depois da instalação bem-sucedida, venha ler o [Guia de Início Rápido](/pt-br/start/get-started.md) ~ Este guia vai ajudar você a dominar rapidamente os recursos principais do x-cmd, incluindo autocompletar, customização de temas, gerenciamento de módulos e gerenciamento de pacotes.

## Instalando no POSIX Shell

Se você usa um shell compatível com POSIX (como `bash`, `zsh`, `ash`, `dash`), pode rodar os comandos a seguir diretamente para concluir a instalação.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Instalando em shell não-POSIX

### Solução recomendada

É recomendável instalar o x-cmd no shell do sistema (por exemplo, bash) e depois ativar o suporte para o shell não-POSIX alvo:

```bash
# primeiro instale o x-cmd
eval "$(curl https://get.x-cmd.com)"

# ative o suporte ao fish
x fish --setup

# reabra o fish para recarregar os arquivos rc
fish
```

### Instalando direto em shell não-POSIX

```bash
## instale o x-cmd
curl https://get.x-cmd.com | sh -i

## ative o suporte do x-cmd para o shell fish
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Documentações relacionadas de shells

- [fish](/pt-br/start/fish.md)
- [elvish](/pt-br/start/elvish.md)
- [nushell](/pt-br/start/nushell.md)
- [xonsh](/pt-br/start/xonsh.md)
- [tcsh](/pt-br/start/tcsh.md)

## Instalando em ambiente de contêiner Linux

Para `CentOS`, `Fedora` e distribuições Linux que já venham com `curl` ou `wget`, você pode usar diretamente os métodos descritos acima.

### Tratamento especial para ambientes de contêiner mínimos

Alguns contêineres Linux mínimos podem não ter as ferramentas necessárias:

- Contêineres baseados em `Debian` (por exemplo, `Debian`, `Ubuntu`) normalmente não incluem `wget` nem `curl` por padrão
- Contêineres `Alpine` já trazem o `wget` embutido, mas versões antigas podem não suportar `https`

Por isso, fornecemos um método de instalação baseado em `docker cp`:

```bash
# Método 1: rode um contêiner novo e instale o x-cmd
x docker run -x -it <container name or id>

# Método 2: instale o x-cmd em um contêiner já existente
x docker setup <container name or id>
```

- Referência: [módulo docker](/pt-br/mod/docker.md)

## Instalando via SSH

:::warning
TODO: a complementar
:::
