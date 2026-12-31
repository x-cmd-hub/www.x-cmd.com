---
url: /pt-br/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Visão geral

O [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) é a interface de linha de comando multiplataforma da Microsoft e seu ambiente de linguagem de script. Originalmente desenhado para administração de sistemas, ele se expandiu para uma ferramenta de uso geral que suporta Windows, macOS e Linux. Este artigo descreve como integrar o x-cmd ao PowerShell na plataforma Windows.

## Instalando o x-cmd

Atualmente, usar o x-cmd no `PowerShell` exige passar pelo `Git-Bash`. Garanta que o Git Bash esteja instalado no seu sistema e que o x-cmd esteja corretamente instalado no ambiente do Git Bash.

::::ol
:::li Método 1: Instalação em uma linha (recomendado)
Execute o comando PowerShell a seguir, e o x-cmd vai baixar, instalar e configurar automaticamente:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Este comando baixa o Git Bash e o x-cmd conforme a necessidade e executa `x pwsh --setup` para concluir a configuração.
:::

:::li Método 2: Configuração manual usando o Git Bash
Execute no Git Bash:

```bash
x pwsh --setup
```
:::
::::

:::info Importante: política de execução do PowerShell
A política de execução padrão do PowerShell pode ser Restricted, o que não permite rodar nenhum script (incluindo arquivos de configuração), impedindo o x-cmd de funcionar direito.

Use `Get-ExecutionPolicy -List` para verificar a política de execução atual. É recomendável usar `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` para definir a política, permitindo que scripts de fontes confiáveis sejam executados.

Para mais informações, veja [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) e a [documentação do Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Customização de temas

Embora o [x-cmd theme](/pt-br/mod/theme.md) só suporte shells POSIX, você consegue efeitos visuais impressionantes no PowerShell com o [Oh My Posh](https://ohmyposh.dev/) e o [starship](https://starship.rs):

```bash
x starship
```

```bash
x ohmyposh
```

Os módulos [ohmyposh](/pt-br/mod/ohmyposh.md) e [starship](/pt-br/mod/starship.md) do x-cmd oferecem pré-visualização de temas e comandos unificados de controle. Depois da instalação e ativação, o tema é carregado automaticamente quando o PowerShell inicia, sem nenhuma configuração adicional.

## Como funciona `x pwsh --setup`

O `x pwsh --setup` acrescenta o seguinte ao perfil do PowerShell:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

Esse código carrega automaticamente o arquivo `_index.ps1` quando o PowerShell inicia. Veja o [código do `x pwsh setup`](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) e o [código-fonte do x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) para mais detalhes.

:::info
`Set-ExecutionPolicy Bypass -Scope Process` define o nível de permissão do processo atual como `Bypass`, garantindo que os scripts sejam executados sem atrito.
:::

## Perguntas frequentes

:::details Recomendação de configuração {open}
Se você instalar outras ferramentas pelo x-cmd (como fzf, asdf), pode ser preciso incluir uma configuração adicional no arquivo de perfil conforme os requisitos dessas ferramentas. É recomendável adicionar o código de configuração customizado **depois** do código de inicialização do x-cmd.
:::

:::details Usando comandos @ {open}
Devido ao significado especial do `@` no PowerShell, alguns comandos do x-cmd (como `@gpt`, `@gemini`) foram alterados para `a:gpt`, `a:gemini` no ambiente PowerShell.
:::

Se você tiver alguma dúvida, fique à vontade para [enviar seu feedback](/pt-br/start/community.md) no [repositório do x-cmd](https://github.com/x-cmd/x-cmd).
