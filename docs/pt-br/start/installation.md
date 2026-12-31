---
url: /pt-br/start/installation.md
---

# Guia de Instalação

Este guia cobre como instalar, atualizar e desinstalar o x-cmd em vários ambientes de shell e sistemas operacionais.

O x-cmd é uma biblioteca/kit de ferramentas de linha de comando desenvolvido com sintaxe compatível com POSIX Shell, desenhado com flexibilidade e operação leve como objetivos principais. Para minimizar o impacto no sistema, o runtime central do x-cmd depende apenas de comandos do sistema já pré-instalados e opera exclusivamente dentro do diretório do usuário, então a instalação e a maioria dos casos de uso não exigem privilégios root.

Existem diferenças entre sistemas e shells. Graças ao feedback e ao suporte dos usuários, o x-cmd oferece soluções para essas variações.

Depois da instalação bem-sucedida, venha ler o [Guia de Início Rápido](/pt-br/start/get-started.md) ~ Este guia vai ajudar você a dominar rapidamente os recursos centrais do x-cmd, incluindo autocompletar, customização de temas, gerenciamento de módulos e gerenciamento de pacotes.

## Usando o script de instalação para POSIX Shell

O método de instalação mais conveniente é usar o script oficial de instalação do x-cmd, hospedado em [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html).

Esse script é escrito em sintaxe compatível com POSIX Shell. Os usuários podem baixá-lo com `curl` ou `wget` e rodá-lo direto no **bash, zsh, dash, ash**.

::::ul
:::li Instale com o comando `curl`
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Instale com o comando `wget`
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="Instalação com o comando curl, instalação com o comando wget"
   size="large"
/>

## Instalando no Fish, Elvish, Nushell, Xonsh, Tcsh

Como o script de instalação usa sintaxe de shell POSIX, ele não roda direto em ambientes de shell não-POSIX. Use os comandos a seguir:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

Depois da instalação, para carregar o x-cmd automaticamente quando o shell iniciar, use o comando `x <shell-name> --setup` para configurar:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Documentação por tópico:
- [fish](/pt-br/start/fish.md)
- [elvish](/pt-br/start/elvish.md)
- [nushell](/pt-br/start/nushell.md)
- [xonsh](/pt-br/start/xonsh.md)
- [tcsh](/pt-br/start/tcsh.md)

## Instalando no Windows e no PowerShell

Oferecemos o script batch [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) para download, que dispara a instalação quando recebe dois cliques.

Alternativamente, você pode chamá-lo pelo PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Documentação detalhada: [Instalação no Windows](/pt-br/start/windows.md), [Tópico PowerShell](/pt-br/start/powershell.md)

## Instalando pelo gerenciador de pacotes do sistema

### Homebrew (macOS e Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

O x-cmd faz parte oficialmente do [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) — os mantenedores do Homebrew publicam bottles pré-compilados para macOS e Linux, sem necessidade de compilação local.

::::ol
:::li Rode o comando de instalação
```sh
brew install x-cmd
```
:::
:::li Depois da instalação bem-sucedida, ative no ambiente do usuário atual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

O x-cmd se candidatou a entrar nos repositórios oficiais do Debian via [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). Um agradecimento especial a [Benj. Mako Hill](https://mako.cc/) (desenvolvedor Debian) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em andamento; situação atual:

1. Construir um pacote `.deb` em conformidade com a política e hospedá-lo onde os revisores possam acessá-lo. Esta etapa está feita; os artefatos estão no [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Levantar um repositório APT oficial com assinaturas GPG e metadados `Release`. O esqueleto [`x-cmd/deb`](https://github.com/x-cmd/deb) já está no lugar; a assinatura GPG está sendo adicionada.

Se você conhece o processo de empacotamento do Debian, fique à vontade para ajudar com revisão, testes ou para recomendar um Sponsor — basta responder no [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

Para detalhes sobre o uso e o empacotamento do pacote deb do x-cmd, veja [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Repositório APT oficial (recomendado)

O x-cmd oferece um repositório APT oficial em [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). O pacote é independente de arquitetura (`Architecture: all`) e cobre automaticamente amd64, arm64, armhf e i386:

::::ol
:::li Adicione o repositório
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Atualize e instale
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Download direto do .deb

Quando não for conveniente adicionar um repositório, baixe o `.deb` do GitHub Releases:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

Depois da instalação bem-sucedida, ative:

```sh
x-cmd
```

### RPM (Fedora)

O x-cmd se candidatou a entrar nos repositórios oficiais do Fedora via [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). Um agradecimento especial a Artur Frenszek-Iwicki (empacotador do Fedora) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em andamento; situação atual:

1. Construir um pacote `.rpm` em conformidade com a política, com várias iterações de revisão. A versão submetida mais recente é a v0.10.10.

2. Antes da aceitação oficial, os builds atuais estão disponíveis pelo [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) oficial do Fedora, cobrindo o Fedora 44 / CentOS Stream 10 / Fedora rawhide.

Se você conhece o empacotamento do Fedora, fique à vontade para ajudar com a revisão ou para recomendar um Sponsor — responda no [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

Para detalhes sobre o uso e o empacotamento do pacote RPM do x-cmd, veja [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Instalação via COPR (recomendado)

O COPR é o serviço oficial de build e distribuição de terceiros do Fedora, assinado automaticamente pela infraestrutura do Fedora, sem nenhuma configuração de confiança extra:

::::ol
:::li Habilite o repositório COPR
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li Instale o x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

Depois da instalação bem-sucedida, ative:

```sh
x-cmd
```


### APK (Alpine)

O x-cmd se candidatou a entrar nos repositórios oficiais do Alpine via [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). Um agradecimento especial a [@qaqland](https://gitlab.alpinelinux.org/qaqland) e a [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em andamento; situação atual:

1. Construir um `APKBUILD` em conformidade com a política e passar nas verificações de build do CI.

2. Levantar um repositório apk oficial com assinaturas GPG. O esqueleto [`x-cmd/apk`](https://github.com/x-cmd/apk) já está no lugar; a assinatura está sendo adicionada.

Se você conhece o empacotamento do Alpine, fique à vontade para ajudar com a revisão ou para recomendar um Sponsor — responda no [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

#### Repositório apk oficial (recomendado)

O x-cmd oferece um repositório apk oficial em [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), com um único pacote independente de arquitetura:

::::ol
:::li Adicione o repositório
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Atualize e instale
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
O repositório ainda não tem assinatura GPG, então a instalação exige `--allow-untrusted`; essa opção pode ser removida assim que a assinatura for habilitada.
:::

Depois da instalação bem-sucedida, ative:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

O x-cmd é publicado atualmente no [AUR](https://aur.archlinux.org/packages/x-cmd), mantido diretamente pelo time do x-cmd. O objetivo de longo prazo é entrar nos repositórios oficiais do Arch (instalável direto via `pacman`), o que exige um Trusted User ou Developer disposto a fazer o sponsorship.

Situação atual:

1. O pacote do AUR é mantido ativamente e sincronizado com as releases do x-cmd.

2. O sinal da comunidade Arch sobre se um pacote do AUR está maduro o bastante para ser promovido aos repositórios oficiais se resume a duas coisas: a contagem de votos no AUR (normalmente 10+ votos já começam a atrair a atenção de TU/Dev) e se há um TU/Dev disposto a fazer o sponsorship. Nenhum dos dois exige escrever uma review — ambos podem ser feitos casualmente.

Se você já instalou o x-cmd, fique à vontade para deixar um voto na [página do AUR](https://aur.archlinux.org/packages/x-cmd); e, se conhece algum TU ou Developer do Arch, considere recomendar o x-cmd. **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

::::ol
:::li Rode o comando de instalação
```sh
sudo yay -S x-cmd
# ou
sudo paru -S x-cmd
```
:::
:::li Depois da instalação bem-sucedida, ative no ambiente do usuário atual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Outros métodos de instalação

::::ul
:::li Contêiner Docker
Em ambientes de contêiner Linux mínimos sem `curl` ou `wget` pré-instalados, você pode usar:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Referência: [documentação do módulo Docker](/pt-br/mod/docker.md)
:::

:::li Instalação remota por SSH
Leve o pacote de instalação all-in-one do x-cmd ao diretório do usuário do servidor remoto via scp, e dispare a extração e a configuração automática.

- Referência: [Instalação em redes isoladas](/pt-br/start/airgap.md)
:::
::::

## Outros gerenciadores de pacotes do sistema

| Gerenciador de pacotes | Status | Acompanhamento |
|---------|------|------|
| apt | Em revisão | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | Em revisão | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | Em revisão | [página do Arch AUR](https://aur.archlinux.org/packages/x-cmd) |
| dnf | Em revisão | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## Perguntas frequentes

### Q: Como atualizo o x-cmd?

Rode `x upgrade`:

```bash
x upgrade
```

Ou rode novamente o script de instalação:

```bash
eval "$(curl https://get.x-cmd.com)"
```

O processo de atualização não apaga versões antigas do x-cmd e não afeta outros ambientes de shell abertos. Veja a [documentação de atualização](/pt-br/start/upgrade.md).


### Q: Como desinstalo o x-cmd?
Rode:

```bash
x uninstall self
```

Isso remove o diretório `~/.x-cmd.root` e limpa os comandos de carregamento do x-cmd dos arquivos de configuração do shell (por exemplo, `~/.bashrc`).

Certifique-se de que nenhum processo em ativo esteja chamando o x-cmd antes de desinstalar. Veja a [documentação de desinstalação](/pt-br/start/uninstall.md).
