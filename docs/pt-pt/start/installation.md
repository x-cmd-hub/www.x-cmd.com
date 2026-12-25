---
url: /pt-pt/start/installation.md
---

# Guia de Instalação

Este guia cobre como instalar, atualizar e desinstalar o x-cmd em vários ambientes de shell e sistemas operativos.

O x-cmd é uma biblioteca/kit de ferramentas de linha de comandos desenvolvido com sintaxe compatível com POSIX Shell, desenhado com flexibilidade e operação leve como objetivos principais. Para minimizar o impacto no sistema, o runtime central do x-cmd depende apenas de comandos do sistema já pré-instalados e opera exclusivamente dentro do diretório do utilizador, então a instalação e a maioria dos casos de utilização não exigem privilégios root.

Existem diferenças entre sistemas e shells. Graças ao feedback e ao suporte dos utilizadores, o x-cmd oferece soluções para essas variações.

Depois da instalação bem-sucedida, vem ler o [Guia de Início Rápido](/pt-pt/start/get-started.md) ~ Este guia vai ajudar-te a dominar rapidamente os recursos centrais do x-cmd, incluindo autocompletar, personalização de temas, gestão de módulos e gestão de pacotes.

## Usar o script de instalação para POSIX Shell

O método de instalação mais conveniente é usar o script oficial de instalação do x-cmd, publicado em [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html).

Esse script é escrito em sintaxe compatível com POSIX Shell. Os utilizadores podem descarregá-lo com `curl` ou `wget` e executá-lo diretamente no **bash, zsh, dash, ash**.

::::ul
:::li Instala com o comando `curl`
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Instala com o comando `wget`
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

## Instalar no Fish, Elvish, Nushell, Xonsh, Tcsh

Como o script de instalação usa sintaxe de shell POSIX, ele não corre diretamente em ambientes de shell não-POSIX. Usa os comandos a seguir:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

Depois da instalação, para carregar o x-cmd automaticamente quando o shell iniciar, usa o comando `x <shell-name> --setup` para configurar:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Documentação por tópico:
- [fish](/pt-pt/start/fish.md)
- [elvish](/pt-pt/start/elvish.md)
- [nushell](/pt-pt/start/nushell.md)
- [xonsh](/pt-pt/start/xonsh.md)
- [tcsh](/pt-pt/start/tcsh.md)

## Instalar no Windows e no PowerShell

Oferecemos o script batch [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) para descarregar, que inicia a instalação com um duplo clique.

Em alternativa, podes chamá-lo pelo PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Documentação detalhada: [Instalação no Windows](/pt-pt/start/windows.md), [Tópico PowerShell](/pt-pt/start/powershell.md)

## Instalar pelo gestor de pacotes do sistema

### Homebrew (macOS e Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

O x-cmd faz parte oficialmente do [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) — os mantenedores do Homebrew publicam bottles pré-compilados para macOS e Linux, sem necessidade de compilação local.

::::ol
:::li Executa o comando de instalação
```sh
brew install x-cmd
```
:::
:::li Depois da instalação bem-sucedida, ativa no ambiente do utilizador atual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

O x-cmd candidatou-se a entrar nos repositórios oficiais do Debian via [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). Um agradecimento especial a [Benj. Mako Hill](https://mako.cc/) (desenvolvedor Debian) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em curso; situação atual:

1. Construir um pacote `.deb` em conformidade com a política e publicá-lo onde os revisores possam aceder à ele. Esta etapa está feita; os artefactos estão no [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Criar um repositório APT oficial com assinaturas GPG e metadados `Release`. O esqueleto [`x-cmd/deb`](https://github.com/x-cmd/deb) já está no lugar; a assinatura GPG está a ser adicionada.

Se conheces o processo de empacotamento do Debian, fica à vontade para ajudar com revisão, testes ou para recomendar um Sponsor — basta responder no [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

Para detalhes sobre o uso e o empacotamento do pacote deb do x-cmd, vê [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Repositório APT oficial (recomendado)

O x-cmd oferece um repositório APT oficial em [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). O pacote é independente de arquitetura (`Architecture: all`) e cobre automaticamente amd64, arm64, armhf e i386:

::::ol
:::li Adiciona o repositório
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Atualiza e instala
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Download direto do .deb

Quando não for conveniente adicionar um repositório, descarrega o `.deb` do GitHub Releases:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

Depois da instalação bem-sucedida, ativa:

```sh
x-cmd
```

### RPM (Fedora)

O x-cmd candidatou-se a entrar nos repositórios oficiais do Fedora via [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). Um agradecimento especial a Artur Frenszek-Iwicki (empacotador do Fedora) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em curso; situação atual:

1. Construir um pacote `.rpm` em conformidade com a política, com várias iterações de revisão. A versão submetida mais recente é a v0.10.10.

2. Antes da aceitação oficial, os builds atuais estão disponíveis pelo [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) oficial do Fedora, cobrindo o Fedora 44 / CentOS Stream 10 / Fedora rawhide.

Se conheces o empacotamento do Fedora, fica à vontade para ajudar com a revisão ou para recomendar um Sponsor — responde no [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

Para detalhes sobre o uso e o empacotamento do pacote RPM do x-cmd, vê [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Instalação via COPR (recomendado)

O COPR é o serviço oficial de build e distribuição de pacotes de terceiros do Fedora, assinado automaticamente pela infraestrutura do Fedora, sem nenhuma configuração de confiança extra:

::::ol
:::li Ativa o repositório COPR
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li Instala o x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

Depois da instalação bem-sucedida, ativa:

```sh
x-cmd
```


### APK (Alpine)

O x-cmd candidatou-se a entrar nos repositórios oficiais do Alpine via [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). Um agradecimento especial a [@qaqland](https://gitlab.alpinelinux.org/qaqland) e a [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) pelo tempo dedicado à revisão e às orientações.

O processo ainda está em curso; situação atual:

1. Construir um `APKBUILD` em conformidade com a política e ser aprovado nas verificações de build do CI.

2. Criar um repositório apk oficial com assinaturas GPG. O esqueleto [`x-cmd/apk`](https://github.com/x-cmd/apk) já está no lugar; a assinatura está a ser adicionada.

Se conheces o empacotamento do Alpine, fica à vontade para ajudar com a revisão ou para recomendar um Sponsor — responde no [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

#### Repositório apk oficial (recomendado)

O x-cmd oferece um repositório apk oficial em [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), com um único pacote independente de arquitetura:

::::ol
:::li Adiciona o repositório
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Atualiza e instala
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
O repositório ainda não tem assinatura GPG, então a instalação exige `--allow-untrusted`; essa opção pode ser removida assim que a assinatura for ativada.
:::

Depois da instalação bem-sucedida, ativa:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

O x-cmd é publicado atualmente no [AUR](https://aur.archlinux.org/packages/x-cmd), mantido diretamente pela equipa do x-cmd. O objetivo de longo prazo é entrar nos repositórios oficiais do Arch (instalável diretamente via `pacman`), o que exige um Trusted User ou Developer disposto a fazer o sponsorship.

Situação atual:

1. O pacote do AUR é mantido ativamente e sincronizado com as releases do x-cmd.

2. O indicador da comunidade Arch sobre se um pacote do AUR está suficientemente maduro para ser promovido aos repositórios oficiais resume-se a duas coisas: a contagem de votos no AUR (normalmente 10+ votos já começam a atrair a atenção de TU/Dev) e se há um TU/Dev disposto a fazer o sponsorship. Nenhum dos dois exige que se escreva uma review — ambos podem ser feitos casualmente.

Se já instalaste o x-cmd, fica à vontade para deixar um voto na [página do AUR](https://aur.archlinux.org/packages/x-cmd); e, se conheces algum TU ou Developer do Arch, considera recomendar o x-cmd. **Agradecemos a todos os desenvolvedores que ajudam o x-cmd a chegar às distribuições principais.**

::::ol
:::li Executa o comando de instalação
```sh
sudo yay -S x-cmd
# ou
sudo paru -S x-cmd
```
:::
:::li Depois da instalação bem-sucedida, ativa no ambiente do utilizador atual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Outros métodos de instalação

::::ul
:::li Contentor Docker
Em ambientes de contentor Linux mínimos sem `curl` ou `wget` pré-instalados, podes usar:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Referência: [documentação do módulo Docker](/pt-pt/mod/docker.md)
:::

:::li Instalação remota por SSH
Leva o pacote de instalação all-in-one do x-cmd ao diretório do utilizador do servidor remoto via scp, e dispara a extração e a configuração automática.

- Referência: [Instalação em redes isoladas](/pt-pt/start/airgap.md)
:::
::::

## Outros gestores de pacotes do sistema

| Gestor de pacotes | Estado | Acompanhamento |
|---------|------|------|
| apt | Em revisão | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | Em revisão | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | Em revisão | [página do Arch AUR](https://aur.archlinux.org/packages/x-cmd) |
| dnf | Em revisão | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## Perguntas frequentes

### Q: Como atualizo o x-cmd?

Executa `x upgrade`:

```bash
x upgrade
```

Ou executa novamente o script de instalação:

```bash
eval "$(curl https://get.x-cmd.com)"
```

O processo de atualização não apaga versões antigas do x-cmd e não afeta outros ambientes de shell abertos. Vê a [documentação de atualização](/pt-pt/start/upgrade.md).


### Q: Como desinstalo o x-cmd?
Executa:

```bash
x uninstall self
```

Isto remove o diretório `~/.x-cmd.root` e limpa os comandos de carregamento do x-cmd dos ficheiros de configuração do shell (por exemplo, `~/.bashrc`).

Certifica-te de que nenhum processo em execução esteja a chamar o x-cmd antes de desinstalar. Vê a [documentação de desinstalação](/pt-pt/start/uninstall.md).
