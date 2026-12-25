---
url: /pt-pt/start/windows.md
---

# Instalar e usar o x-cmd em sistemas Windows

🎯 Este documento descreve como instalar e usar o `x-cmd` em ambientes `WSL`, `Git-Bash`, `Cygwin` e `Mingw` no Windows.

## Instalar o x-cmd

:::::ol
::::li Método 1: instalação por script de shell (para utilizadores de linha de comandos)
Adequado aos ambientes WSL, Git-Bash (Git-For-Windows), Cygwin e MinGw. O método de instalação é o mesmo da [instalação no Linux](/pt-pt/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- O `x-cmd` pode ser executado no `WSL1`, mas o desenvolvimento do `WSL1` parou e o sistema PKG não foi adaptado ao `WSL1`. É recomendável usar o `WSL2`
- O `x-cmd` tem otimizações de desempenho para o `Git-Bash`, mas, por causa dos seus mecanismos, ainda há alguma diferença de desempenho em comparação com o `WSL2`
:::
::::

::::li Método 2: instalação pelo script `x-cmd.bat` (para iniciantes na linha de comandos)
O [`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) é um script batch preparado especialmente para utilizadores do Windows, que não exige privilégios de administrador:

1. [Descarrega o `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. Faz duplo clique para executar e aguarda que a instalação termine. A consola de comandos abre automaticamente depois da instalação
3. Depois da primeira instalação, o `x-cmd.bat` pode servir de atalho rápido. É recomendável colocá-lo no ambiente de trabalho

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Sobre o aviso do Windows SmartScreen
- O Windows SmartScreen bloqueia conteúdo de origens desconhecidas, e esse é um mecanismo de segurança
- O `x-cmd.bat` descarregado do site oficial do x-cmd (HTTPS) tem o código open source alojado no [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- Estamos a procurar a certificação do Windows SmartScreen. Por enquanto, é preciso permitir manualmente para contornar o bloqueio
:::
::::

::::li Método 3: instalação pelo script do PowerShell (para utilizadores de PowerShell)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Este script descarrega automaticamente o `x-cmd.bat`, executa a instalação e configura o `x pwsh --setup`.

:::warning Política de execução
- Para executar scripts do PowerShell, pode ser preciso ajustar a política de execução:
- Consultar a política atual: `Get-ExecutionPolicy -List`
- Modificar a política para permitir a execução de scripts: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Referência: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [documentação do Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Problemas comuns de instalação

### Sem permissão de instalação

Se és utilizador do Windows PowerShell, podes encontrar restrições à instalação do Git for Windows durante o processo de instalação:

1. Descarrega o pacote de instalação da arquitetura correspondente na [página de releases do gitbash](https://github.com/git-for-windows/git/releases/) (por exemplo, Git-${version}-64-bit.tar.bz2) e extrai
2. Executa o `bash.exe` no diretório `bin`
3. Executa `eval "$(curl https://get.x-cmd.com)"` no terminal aberto para concluir a instalação

## Usar o x-cmd

### Em POSIX Shell (Bash, Zsh)

Depois da instalação bem-sucedida, vai ler o [Guia de Início Rápido](/pt-pt/start/get-started.md) ~ Este guia ajuda-te a dominar rapidamente as principais funcionalidades do x-cmd.

### Em shell não-POSIX (Fish, Elvish, Nushell, Xonsh)

Depois da instalação bem-sucedida, executa o comando correspondente para carregar o x-cmd automaticamente ao abrir o shell de destino:

```bash
x fish --setup
```

Este comando acrescenta uma linha de código para carregar o x-cmd no ficheiro de configuração do Fish.

Mais documentação sobre shells não-POSIX:
- [fish](/pt-pt/start/fish.md)
- [elvish](/pt-pt/start/elvish.md)
- [nushell](/pt-pt/start/nushell.md)
- [xonsh](/pt-pt/start/xonsh.md)
- [tcsh](/pt-pt/start/tcsh.md)

## Melhorias do gestor de pacotes do Windows

O x-cmd oferece os módulos a seguir para melhorar a experiência com os gestores de pacotes:

::::ul
:::li [x scoop](/pt-pt/mod/scoop.md)
Um gestor de ferramentas open source apoiado pela comunidade do scoop, com pesquisa rápida de software e configuração de proxy/espelho.
:::
:::li [x choco](/pt-pt/mod/choco.md)
Um gestor de ferramentas de software do Windows com longa tradição.
:::
:::li [x winget](/pt-pt/mod/winget.md)
Um gestor de ferramentas de software fornecido oficialmente pela Microsoft, com pesquisa rápida de software e configuração de proxy/espelho.
:::
::::

## Melhorias da experiência de utilização no WSL2

### Interação melhor com o Windows no ambiente WSL

- Se o WSL for detetado, as aplicações de desktop passam a usar as aplicações GUI do Windows: `x open <file|url>` e `x browse <file|url>` abrem o navegador predefinido do Windows
- O [módulo pwsh](/pt-pt/mod/pwsh.md) usa o PowerShell para implementar a obtenção e a gestão das informações do host

### Comandos wslx e wslr

A partir da v0.5.10, os comandos `wslx` e `wslr` e o [módulo wsl](/pt-pt/mod/wsl.md) são disponibilizados para melhorar a utilização do WSL:

```bash
# executa x ls no ambiente wsl
wslx ls

# executa jq no ambiente wsl; o wslr carrega o binpath sob o espaço de utilizador predefinido do wsl
wslr jq
```

## Perguntas frequentes

:::details [Instalar o x-cmd com a instalação de software restrita](#no-installation-permission) {open}
Se encontrares restrições de instalação do git for windows durante o processo de instalação do x-cmd, consulta a solução na secção «Sem permissão de instalação».
:::

:::details Por que o x-cmd não tem suporte ao Busybox-For-Windows? {open}
Atualmente o x-cmd não funciona diretamente no **Busybox-For-Windows**:
- O `busybox for windows` não tem emulação de alguns ficheiros de sistema
- A compatibilidade acrescentaria uma complexidade interna excessiva e reduziria a qualidade da engenharia
- Considerando os cenários reais de utilização e a popularidade crescente do WSL2, o desenvolvimento nessa direção está temporariamente pausado
:::

:::details Esforços de otimização do x-cmd no Windows {open}
1. Apesar dos problemas de desempenho do Git-Bash, o x-cmd fez adaptações no theme e noutros módulos para garantir a experiência de utilização
2. O WSL2 oferece uma experiência Linux quase perfeita, e o x-cmd opera com eficiência nele
3. Para os utilizadores do Windows, são disponibilizados módulos como [pwsh](/pt-pt/mod/pwsh.md), [scoop](/pt-pt/mod/scoop.md), [winget](/pt-pt/mod/winget.md) e [choco](/pt-pt/mod/choco.md)
:::
