---
url: /pt-br/start/windows.md
---

# Instalando e usando o x-cmd em sistemas Windows

🎯 Este documento descreve como instalar e usar o `x-cmd` em ambientes `WSL`, `Git-Bash`, `Cygwin` e `Mingw` em sistemas Windows.

## Instalando o x-cmd

:::::ol
::::li Método 1: instalação por script de shell (para usuários de linha de comando)
Adequado para os ambientes WSL, Git-Bash (Git-For-Windows), Cygwin e MinGw. O método de instalação é o mesmo da [instalação no Linux](/pt-br/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- O `x-cmd` roda no `WSL1`, mas o desenvolvimento do `WSL1` parou e o sistema PKG não foi adaptado para o `WSL1`. É recomendável usar o `WSL2`
- O `x-cmd` tem otimizações de performance para o `Git-Bash`, mas, por causa dos mecanismos dele, ainda há alguma diferença de performance em comparação com o `WSL2`
:::
::::

::::li Método 2: instalação pelo script `x-cmd.bat` (para iniciantes na linha de comando)
O [`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) é um script batch preparado especialmente para usuários de Windows, que não exige privilégios de administrador:

1. [Baixe o `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. Dê dois cliques para executar e espere a instalação terminar. A interface de linha de comando abre automaticamente depois da instalação
3. Depois da primeira instalação, o `x-cmd.bat` pode servir como atalho rápido. É recomendável colocá-lo na área de trabalho

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Sobre o aviso do Windows SmartScreen
- O Windows SmartScreen bloqueia conteúdo de origens desconhecidas, e isso é um mecanismo de segurança
- O `x-cmd.bat` baixado do site oficial do x-cmd (HTTPS) tem o código open source hospedado no [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- Estamos buscando a certificação do Windows SmartScreen. Por enquanto, é preciso permitir manualmente para contornar o bloqueio
:::
::::

::::li Método 3: instalação pelo script do PowerShell (para usuários de PowerShell)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Esse script baixa automaticamente o `x-cmd.bat`, executa a instalação e configura o `x pwsh --setup`.

:::warning Política de execução
- Para executar scripts do PowerShell, pode ser preciso ajustar a política de execução:
- Ver a política atual: `Get-ExecutionPolicy -List`
- Modificar a política para permitir a execução de scripts: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Referência: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [documentação do Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Problemas comuns de instalação

### Sem permissão de instalação

Se você é usuário de Windows PowerShell, pode encontrar restrições de permissão de instalação do Git for Windows durante o processo de instalação:

1. Baixe o pacote de instalação da arquitetura correspondente na [página de releases do gitbash](https://github.com/git-for-windows/git/releases/) (por exemplo, Git-${version}-64-bit.tar.bz2) e extraia
2. Rode o `bash.exe` no diretório `bin`
3. Rode `eval "$(curl https://get.x-cmd.com)"` no terminal aberto para concluir a instalação

## Usando o x-cmd

### Em POSIX Shell (Bash, Zsh)

Depois da instalação bem-sucedida, venha ler o [Guia de Início Rápido](/pt-br/start/get-started.md) ~ Este guia vai ajudar você a dominar rapidamente os recursos centrais do x-cmd.

### Em shell não-POSIX (Fish, Elvish, Nushell, Xonsh)

Depois da instalação bem-sucedida, rode o comando correspondente para carregar o x-cmd automaticamente ao abrir o shell alvo:

```bash
x fish --setup
```

Esse comando acrescenta uma linha de código para carregar o x-cmd no arquivo de configuração do Fish.

Mais documentação de shells não-POSIX:
- [fish](/pt-br/start/fish.md)
- [elvish](/pt-br/start/elvish.md)
- [nushell](/pt-br/start/nushell.md)
- [xonsh](/pt-br/start/xonsh.md)
- [tcsh](/pt-br/start/tcsh.md)

## Aprimoramentos do gerenciador de pacotes do Windows

O x-cmd oferece os módulos a seguir para melhorar a experiência com gerenciadores de pacotes:

::::ul
:::li [x scoop](/pt-br/mod/scoop.md)
Um gerenciador de ferramentas open source apoiado pela comunidade do scoop, com busca rápida de softwares e configuração de proxy/espelho.
:::
:::li [x choco](/pt-br/mod/choco.md)
Um gerenciador de ferramentas de software do Windows com longa tradição.
:::
:::li [x winget](/pt-br/mod/winget.md)
Um gerenciador de ferramentas de software fornecido oficialmente pela Microsoft, com busca rápida de softwares e configuração de proxy/espelho.
:::
::::

## Aprimoramentos da experiência de uso no WSL2

### Interação melhor com o Windows no ambiente WSL

- Se o WSL for detectado, o comportamento dos aplicativos de desktop usará os aplicativos GUI do Windows: `x open <file|url>` e `x browse <file|url>` abrem o navegador padrão do Windows
- O [módulo pwsh](/pt-br/mod/pwsh.md) usa o PowerShell para implementar a obtenção e o gerenciamento das informações do host

### Comandos wslx e wslr

A partir da v0.5.10, os comandos `wslx` e `wslr` e o [módulo wsl](/pt-br/mod/wsl.md) são oferecidos para melhorar o uso do wsl:

```bash
# roda x ls no ambiente wsl
wslx ls

# roda jq no ambiente wsl; o wslr carrega o binpath sob o espaço de usuário padrão do wsl
wslr jq
```

## Perguntas frequentes

:::details [Instalando o x-cmd com a instalação de software restrita](#no-installation-permission) {open}
Se encontrar restrições de instalação do git for windows durante o processo de instalação do x-cmd, veja a solução na seção "Sem permissão de instalação".
:::

:::details Por que o x-cmd não suporta o Busybox-For-Windows? {open}
Atualmente o x-cmd não roda diretamente no **Busybox-For-Windows**:
- O `busybox for windows` não tem emulação de alguns arquivos de sistema
- A compatibilidade levaria a um design interno excessivamente complexo e reduziria a qualidade da engenharia
- Considerando os cenários reais de uso e a popularidade crescente do WSL2, o desenvolvimento nessa direção está temporariamente pausado
:::

:::details Esforços de otimização do x-cmd no Windows {open}
1. Apesar dos problemas de performance do Git-Bash, o x-cmd fez adaptações no theme e em outros módulos para garantir a experiência de uso
2. O WSL2 oferece uma experiência Linux quase perfeita, e o x-cmd opera com eficiência nele
3. Para os usuários de Windows, são oferecidos módulos como [pwsh](/pt-br/mod/pwsh.md), [scoop](/pt-br/mod/scoop.md), [winget](/pt-br/mod/winget.md) e [choco](/pt-br/mod/choco.md)
:::
