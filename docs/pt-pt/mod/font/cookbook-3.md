---
url: /pt-pt/mod/font/cookbook-3.md
---

# Fontes nos gestores de pacotes do sistema

Às vezes, instalar o x-cmd pode não ser conveniente; ainda assim, os utilizadores podem instalar fontes na máquina de destino usando o gestor de pacotes nativo dela.

## brew -- aplicável ao macOS e ao Linux (via Linuxbrew)

Os pacotes de fonte do Brew costumam começar com `font-` e normalmente ficam no repositório de Cask `homebrew/cask-fonts`.

**Procurar fontes**

Para procurar todos os pacotes de fonte disponíveis, tu podes usar:

```bash
brew search font-
```

Como alternativa, se souber parte do nome da fonte, como `fira-code`:

```bash
brew search font-fira-code
```

**Instalar fontes**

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

O `apt` é o gestor de pacotes do Debian e das suas distribuições derivadas (como Ubuntu, Kali Linux e Mint). Os pacotes de fonte costumam começar com `fonts-`.

**Atualizar as listas de pacotes**

Antes de procurar e instalar, é recomendável atualizar a tua lista local de pacotes:

```bash
sudo apt update
```

**Procurar fontes**

Para procurar fontes, usa o comando `apt search`. Por exemplo, para procurar todos os pacotes de fonte:

```bash
apt search fonts-
```

Para procurar fontes específicas, como `fira` ou `noto`:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Instalar fontes**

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

Os repositórios oficiais do Debian/Ubuntu podem não oferecer diretamente todas as Nerd Fonts mais recentes. Talvez tu precises:
1.  Instalar fontes base como `fonts-hack-ttf` ou `fonts-fira-code` e depois descarregar manualmente as versões Nerd Font já corrigidas.
2.  Adicionar um PPA (Personal Package Archive) de terceiros, como o `ppa:rael-gc/ubuntu-fonts` (verifica a segurança dele por conta própria).
3.  Descarregar direto do repositório de Nerd Fonts no GitHub e instalar manualmente (abordagem recomendada, por dar mais flexibilidade).

## apk -- aplicável ao Alpine Linux

O `apk` é o gestor de pacotes do Alpine Linux, conhecido pela leveza e pela segurança.

**Atualizar as listas de pacotes**

Antes de procurar e instalar, é recomendável atualizar a tua lista local de pacotes:

```bash
sudo apk update
```

**Procurar fontes**

Para procurar fontes, usa o comando `apk search`. Por exemplo:

```bash
apk search font-
```

Para procurar fontes específicas, como `noto`:

```bash
apk search font-noto
```

**Instalar fontes**

Para instalar a fonte Noto:

```bash
sudo apk add font-noto
```

Para instalar a fonte Fira Code (se disponível):

```bash
sudo apk add font-fira-code
```

**Considerações sobre as Nerd Fonts**

Os repositórios oficiais do Alpine Linux oferecem menos Nerd Fonts diretamente. Normalmente, tu vais precisar:
1.  Descarregar manualmente as Nerd Fonts e colocá-las em diretórios como `/usr/share/fonts/TTF/` ou `/usr/local/share/fonts/`.
2.  Executar `fc-cache -fv` para atualizar a cache de fontes.

## pacman -- aplicável ao Arch Linux, Manjaro, EndeavourOS e distribuições semelhantes

O `pacman` é o gestor de pacotes do Arch Linux e das suas distribuições derivadas (como o Manjaro).

**Atualizar as listas de pacotes**

Antes de procurar e instalar, é recomendável sincronizar o teu banco local de pacotes:

```bash
sudo pacman -Sy
```

**Procurar fontes**

Para procurar fontes, usa o comando `pacman -Ss`. Por exemplo:

```bash
pacman -Ss font
```

Para procurar as Nerd Fonts:

```bash
pacman -Ss nerd-font
```

**Instalar fontes**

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

O `scoop` é um instalador de linha de comandos para o Windows, parecido com o Homebrew no macOS. Ele organiza os pacotes de software por "buckets".

**Instalar o Scoop (se ainda não estiver instalado)**

Executa o seguinte no PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Só precisa ser executado uma vez
irm get.scoop.sh | iex
```

**Adicionar buckets de fontes**

As fontes do Scoop costumam ficar em buckets como `nerd-fonts` ou `extras`. Tu precisas antes adicionar esses buckets:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Procurar fontes**

Para procurar fontes, usa o comando `scoop search`. Por exemplo:

```powershell
scoop search font
```

Para procurar as Nerd Fonts:

```powershell
scoop search nerd-font
```

**Instalar fontes**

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

*   Fontes instaladas via `scoop` costumam ser registadas automaticamente no diretório de fontes do Windows.
*   Depois da instalação, talvez seja preciso reiniciar o terminal ou as aplicações para que as fontes recém-instaladas apareçam.
*   O `scoop` oferece um jeito muito prático de gerir fontes no Windows, especialmente as Nerd Fonts.
