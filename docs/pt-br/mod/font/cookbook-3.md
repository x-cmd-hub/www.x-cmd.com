---
url: /pt-br/mod/font/cookbook-3.md
---

# Fontes nos gerenciadores de pacotes do sistema

Às vezes, instalar o x-cmd pode não ser conveniente; ainda assim, os usuários podem instalar fontes na máquina de destino usando o gerenciador de pacotes nativo dela.

## brew -- aplicável ao macOS e ao Linux (via Linuxbrew)

Os pacotes de fonte do Brew costumam começar com `font-` e normalmente ficam no repositório de Cask `homebrew/cask-fonts`.

**Buscando fontes**

Para buscar todos os pacotes de fonte disponíveis, você pode usar:

```bash
brew search font-
```

Como alternativa, se souber parte do nome da fonte, como `fira-code`:

```bash
brew search font-fira-code
```

**Instalando fontes**

Para instalar a Fira Code Nerd Font:

```bash
brew install font-fira-code-nerd-font
```

Para instalar a Noto Sans CJK:

```bash
brew install font-noto-sans-cjk
```

Para instalar a Hack Nerd Font:

```bash
brew install font-hack-nerd-font
```

## apt -- aplicável ao Debian, Ubuntu, Kali e distribuições semelhantes

O `apt` é o gerenciador de pacotes do Debian e das suas distribuições derivadas (como Ubuntu, Kali Linux e Mint). Os pacotes de fonte costumam começar com `fonts-`.

**Atualizando as listas de pacotes**

Antes de buscar e instalar, é recomendável atualizar a sua lista local de pacotes:

```bash
sudo apt update
```

**Buscando fontes**

Para buscar fontes, use o comando `apt search`. Por exemplo, para buscar todos os pacotes de fonte:

```bash
apt search fonts-
```

Para buscar fontes específicas, como `fira` ou `noto`:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Instalando fontes**

Para instalar a fonte Fira Code:

```bash
sudo apt install fonts-firacode
```

Para instalar a fonte Noto CJK (que inclui caracteres chineses, japoneses e coreanos):

```bash
sudo apt install fonts-noto-cjk
```

Para instalar as fontes Powerline (comumente usadas para personalizar o terminal):

```bash
sudo apt install fonts-powerline
```

**Considerações sobre as Nerd Fonts**

Os repositórios oficiais do Debian/Ubuntu podem não oferecer diretamente todas as Nerd Fonts mais recentes. Talvez você precise:
1.  Instalar fontes base como `fonts-hack-ttf` ou `fonts-fira-code` e depois baixar manualmente as versões Nerd Font já corrigidas.
2.  Adicionar um PPA (Personal Package Archive) de terceiros, como o `ppa:rael-gc/ubuntu-fonts` (verifique a segurança dele por conta própria).
3.  Baixar direto do repositório de Nerd Fonts no GitHub e instalar manualmente (abordagem recomendada, por dar mais flexibilidade).

## apk -- aplicável ao Alpine Linux

O `apk` é o gerenciador de pacotes do Alpine Linux, conhecido pela leveza e pela segurança.

**Atualizando as listas de pacotes**

Antes de buscar e instalar, é recomendável atualizar a sua lista local de pacotes:

```bash
sudo apk update
```

**Buscando fontes**

Para buscar fontes, use o comando `apk search`. Por exemplo:

```bash
apk search font-
```

Para buscar fontes específicas, como `noto`:

```bash
apk search font-noto
```

**Instalando fontes**

Para instalar a fonte Noto:

```bash
sudo apk add font-noto
```

Para instalar a fonte Fira Code (se disponível):

```bash
sudo apk add font-fira-code
```

**Considerações sobre as Nerd Fonts**

Os repositórios oficiais do Alpine Linux oferecem menos Nerd Fonts diretamente. Normalmente, você vai precisar:
1.  Baixar manualmente as Nerd Fonts e colocá-las em diretórios como `/usr/share/fonts/TTF/` ou `/usr/local/share/fonts/`.
2.  Rodar `fc-cache -fv` para atualizar o cache de fontes.

## pacman -- aplicável ao Arch Linux, Manjaro, EndeavourOS e distribuições semelhantes

O `pacman` é o gerenciador de pacotes do Arch Linux e das suas distribuições derivadas (como o Manjaro).

**Atualizando as listas de pacotes**

Antes de buscar e instalar, é recomendável sincronizar o seu banco local de pacotes:

```bash
sudo pacman -Sy
```

**Buscando fontes**

Para buscar fontes, use o comando `pacman -Ss`. Por exemplo:

```bash
pacman -Ss font
```

Para buscar as Nerd Fonts:

```bash
pacman -Ss nerd-font
```

**Instalando fontes**

Para instalar a fonte Fira Code:

```bash
sudo pacman -S ttf-fira-code
```

Para instalar a fonte Noto CJK:

```bash
sudo pacman -S noto-fonts-cjk
```

Para instalar as Nerd Fonts mais comuns (por exemplo, a Hack Nerd Font):

```bash
sudo pacman -S ttf-hack-nerd
```

Para instalar os símbolos das Nerd Fonts (caso seja preciso uma fonte de símbolos separada):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**Considerações sobre a AUR (Arch User Repository)**

Muitas das Nerd Fonts mais recentes ou menos comuns podem não estar nos repositórios oficiais, mas dá para encontrá-las na AUR (Arch User Repository). Instalar pacotes da AUR normalmente exige um auxiliar de AUR (como o `yay` ou o `paru`).

Por exemplo, para instalar a Fira Code Nerd Font usando o `yay`:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- aplicável ao Windows

O `scoop` é um instalador de linha de comando para o Windows, parecido com o Homebrew no macOS. Ele organiza os pacotes de software por "buckets".

**Instalando o Scoop (se ainda não estiver instalado)**

Rode o seguinte no PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Só precisa ser executado uma vez
irm get.scoop.sh | iex
```

**Adicionando buckets de fontes**

As fontes do Scoop costumam ficar em buckets como `nerd-fonts` ou `extras`. Você precisa antes adicionar esses buckets:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Buscando fontes**

Para buscar fontes, use o comando `scoop search`. Por exemplo:

```powershell
scoop search font
```

Para buscar as Nerd Fonts:

```powershell
scoop search nerd-font
```

**Instalando fontes**

Para instalar a Fira Code Nerd Font:

```powershell
scoop install fira-code-nerd-font
```

Para instalar a Hack Nerd Font:

```powershell
scoop install hack-nerd-font
```

Para instalar as Noto Fonts (possivelmente encontradas no bucket `extras`):

```powershell
scoop install noto-fonts
```

**Dicas**

*   Fontes instaladas via `scoop` costumam ser registradas automaticamente no diretório de fontes do Windows.
*   Depois da instalação, talvez seja preciso reiniciar o terminal ou os aplicativos para que as fontes recém-instaladas apareçam.
*   O `scoop` oferece um jeito muito prático de gerenciar fontes no Windows, especialmente as Nerd Fonts.
