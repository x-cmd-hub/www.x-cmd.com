---
url: /start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Overview

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) is Microsoft's cross-platform command line interface and scripting language environment. Originally designed for system administration, it has expanded into a general-purpose tool supporting Windows, macOS, and Linux. This article describes how to integrate x-cmd into PowerShell on the Windows platform.

## Installing x-cmd

Currently, using x-cmd in `PowerShell` requires calling through `Git-Bash`. Ensure Git Bash is installed on your system and x-cmd is properly installed in the Git Bash environment.

::::ol
:::li Method 1: One-Line Installation (Recommended)
Execute the following PowerShell command, and x-cmd will automatically download, install, and configure:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

This command will automatically download Git Bash and x-cmd as needed, and execute `x pwsh --setup` to complete configuration.
:::

:::li Method 2: Manual Configuration Using Git Bash
Execute in Git Bash:

```bash
x pwsh --setup
```
:::
::::

:::info Important: PowerShell Execution Policy
PowerShell's default execution policy may be Restricted, which does not allow running any scripts (including configuration files), preventing x-cmd from working properly.

Use `Get-ExecutionPolicy -List` to check the current execution policy. It is recommended to use `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` to set the execution policy, allowing scripts from trusted sources to run.

For more information, see [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) and [Set-ExecutionPolicy Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Theme Customization

Although [x-cmd theme](/mod/theme.md) only supports POSIX shells, you can achieve stunning visual effects in PowerShell through [Oh My Posh](https://ohmyposh.dev/) and [starship](https://starship.rs):

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd's [ohmyposh](/mod/ohmyposh.md) and [starship](/mod/starship.md) modules provide theme previews and unified control commands. After installation and activation, the theme loads automatically when PowerShell starts, no additional configuration needed.

## How `x pwsh --setup` Works

`x pwsh --setup` adds the following to the PowerShell profile:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

This code automatically loads the `_index.ps1` file when PowerShell starts. See [`x pwsh setup` code](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) and [x-cmd source](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) for more details.

:::info
`Set-ExecutionPolicy Bypass -Scope Process` sets the current process permission level to `Bypass`, ensuring scripts execute smoothly.
:::

## FAQ

:::details Configuration Recommendation {open}
If you install other tools through x-cmd (such as fzf, asdf), additional configuration may be required in the profile file according to those tools' requirements. It is recommended to add custom configuration code **after** the x-cmd startup code.
:::

:::details Using @ Commands {open}
Due to the special meaning of `@` in PowerShell, some x-cmd commands (such as `@gpt`, `@gemini`) have been changed to `a:gpt`, `a:gemini` in the PowerShell environment.
:::

If you have any questions, feel free to [provide feedback](/start/community.md) at the [x-cmd source repository](https://github.com/x-cmd/x-cmd).
