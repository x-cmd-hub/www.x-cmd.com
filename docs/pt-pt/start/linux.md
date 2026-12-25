---
url: /pt-pt/start/linux.md
---

# Linux e macOS

🎯 Este documento descreve como instalar o `x-cmd` em sistemas `MacOS` e em distribuições Linux como `Ubuntu`, `Debian`, `Fedora` e `Alpine`.

Depois da instalação bem-sucedida, vai ler o [Guia de Início Rápido](/pt-pt/start/get-started.md) ~ Este guia ajuda-te a dominar rapidamente as principais funcionalidades do x-cmd, incluindo a conclusão automática, a personalização de temas, a gestão de módulos e a gestão de pacotes.

## Instalar no POSIX Shell

Se usas um shell compatível com POSIX (como `bash`, `zsh`, `ash`, `dash`), podes executar diretamente os comandos seguintes para concluir a instalação.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Instalar em shell não-POSIX

### Solução recomendada

É recomendável instalar o x-cmd no shell do sistema (por exemplo, o bash) e depois ativar o suporte para o shell não-POSIX de destino:

```bash
# primeiro instala o x-cmd
eval "$(curl https://get.x-cmd.com)"

# ativa o suporte ao fish
x fish --setup

# reabre o fish para recarregar os ficheiros rc
fish
```

### Instalar direto em shell não-POSIX

```bash
## instala o x-cmd
curl https://get.x-cmd.com | sh -i

## ativa o suporte do x-cmd para o shell fish
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Documentação relacionada com shells

- [fish](/pt-pt/start/fish.md)
- [elvish](/pt-pt/start/elvish.md)
- [nushell](/pt-pt/start/nushell.md)
- [xonsh](/pt-pt/start/xonsh.md)
- [tcsh](/pt-pt/start/tcsh.md)

## Instalar em ambiente de contentor Linux

Para `CentOS`, `Fedora` e distribuições Linux que já venham com `curl` ou `wget`, podes usar diretamente os métodos descritos acima.

### Tratamento especial para ambientes de contentor mínimos

Alguns contentores Linux mínimos podem não ter as ferramentas necessárias:

- Contentores baseados em `Debian` (por exemplo, `Debian`, `Ubuntu`) normalmente não incluem `wget` nem `curl` por defeito
- Contentores `Alpine` já trazem o `wget` embebido, mas versões antigas podem não suportar `https`

Por isso, fornecemos um método de instalação baseado em `docker cp`:

```bash
# Método 1: executa um contentor novo e instala o x-cmd
x docker run -x -it <container name or id>

# Método 2: instala o x-cmd num contentor já existente
x docker setup <container name or id>
```

- Referência: [módulo docker](/pt-pt/mod/docker.md)

## Instalar via SSH

:::warning
TODO: a complementar
:::
