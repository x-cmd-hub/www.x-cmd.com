---
url: /pt-pt/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Visão geral

O [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) é a interface de linha de comandos multiplataforma da Microsoft e o seu ambiente de script. Originalmente idealizado para a administração de sistemas, expandiu-se para uma ferramenta de uso geral que funciona no Windows, no macOS e no Linux. Este artigo descreve como integrar o x-cmd no PowerShell na plataforma Windows.

## Instalar o x-cmd

Atualmente, usar o x-cmd no `PowerShell` exige passar pelo `Git Bash`. Garante que o Git Bash está instalado no teu sistema e que o x-cmd está corretamente instalado no ambiente do Git Bash.

::::ol
:::li Método 1: Instalação numa linha (recomendado)
Executa o comando PowerShell seguinte e o x-cmd descarrega, instala e configura automaticamente:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Este comando descarrega o Git Bash e o x-cmd, se necessário, e executa `x pwsh --setup` para concluir a configuração.
:::

:::li Método 2: Configuração manual usando o Git Bash
Executa no Git Bash:

```bash
x pwsh --setup
```
:::
::::

:::info Importante: política de execução do PowerShell
A política de execução por defeito do PowerShell pode ser Restricted, o que não permite executar nenhum script (incluindo ficheiros de configuração), impedindo o x-cmd de funcionar corretamente.

Usa `Get-ExecutionPolicy -List` para verificar a política de execução atual. Recomenda-se usar `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` para definir a política, permitindo que scripts de fontes fiáveis sejam executados.

Para mais informações, vê [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) e a [documentação do Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Personalização de temas

Embora o [x-cmd theme](/pt-pt/mod/theme.md) só suporte shells POSIX, tu consegues efeitos visuais impressionantes no PowerShell com o [Oh My Posh](https://ohmyposh.dev/) e o [starship](https://starship.rs):

```bash
x starship
```

```bash
x ohmyposh
```

Os módulos [ohmyposh](/pt-pt/mod/ohmyposh.md) e [starship](/pt-pt/mod/starship.md) do x-cmd oferecem pré-visualização dos temas e comandos de controlo unificados. Depois da instalação e da ativação, o tema é carregado automaticamente quando o PowerShell inicia, sem qualquer configuração adicional.

## Como funciona `x pwsh --setup`

O `x pwsh --setup` acrescenta o seguinte ao perfil do PowerShell:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

Esse código carrega automaticamente o ficheiro `_index.ps1` quando o PowerShell inicia. Vê o [código do `x pwsh setup`](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) e o [código-fonte do x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) para mais detalhes.

:::info
`Set-ExecutionPolicy Bypass -Scope Process` define o nível de permissão do processo atual como `Bypass`, garantindo que os scripts sejam executados sem obstáculos.
:::

## Perguntas frequentes

:::details Recomendação de configuração {open}
Se instalares outras ferramentas pelo x-cmd (como o fzf, o asdf), pode ser preciso incluir uma configuração adicional no ficheiro de perfil conforme os requisitos dessas ferramentas. Recomenda-se adicionar o código de configuração personalizado **depois** do código de inicialização do x-cmd.
:::

:::details Usando comandos @ {open}
Devido ao significado especial do `@` no PowerShell, alguns comandos do x-cmd (como `@gpt`, `@gemini`) foram alterados para `a:gpt`, `a:gemini` no ambiente PowerShell.
:::

Se tiveres alguma dúvida, fica à vontade para [enviar o teu feedback](/pt-pt/start/community.md) no [repositório do x-cmd](https://github.com/x-cmd/x-cmd).
