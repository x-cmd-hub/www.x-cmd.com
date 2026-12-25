---
url: /start/windows.md
---

# Installing and Using x-cmd on Windows Systems

🎯 This document describes how to install and use `x-cmd` in `WSL`, `Git-Bash`, `Cygwin`, and `Mingw` environments on Windows systems.

## Installing x-cmd

:::::ol
::::li Method 1: Using shell script installation (for command-line users)
Suitable for WSL, Git-Bash (Git-For-Windows), Cygwin, MinGw environments. The installation method is the same as [installation on Linux](/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` can run on `WSL1`, but `WSL1` development has stalled, and the PKG system is not adapted for `WSL1`. It is recommended to use `WSL2`
- `x-cmd` has performance optimizations for `Git-Bash`, but due to its mechanisms, there is still some performance difference compared to `WSL2`
:::
::::

::::li Method 2: Using `x-cmd.bat` script installation (for command-line beginners)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) is a batch script specially prepared for Windows users, requiring no administrator privileges:

1. [Download `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. Double-click to run and wait for the installation to complete. The command-line interface will open automatically after installation
3. After the first installation, `x-cmd.bat` can be used as a quick launcher. It is recommended to place it on the desktop

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info About Windows SmartScreen Warning
- Windows SmartScreen blocks content from unknown sources, which is a security mechanism
- The `x-cmd.bat` downloaded from the x-cmd official website (HTTPS) has open-source code hosted on [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- We are seeking Windows SmartScreen certification. Currently, manual allowance is required to bypass the block
:::
::::

::::li Method 3: Using PowerShell script installation (for PowerShell users)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

This script will automatically download `x-cmd.bat`, execute the installation, and configure `x pwsh --setup`.

:::warning Execution Policy
- To execute PowerShell scripts, you may need to adjust the execution policy:
- View current policy: `Get-ExecutionPolicy -List`
- Modify policy to allow script execution: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Reference: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [Set-ExecutionPolicy Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Common Installation Issues

### No Installation Permission

If you are a Windows PowerShell user, you may encounter Git for Windows installation permission restrictions during the installation process:

1. Download the corresponding architecture installation package from the [gitbash releases page](https://github.com/git-for-windows/git/releases/) (e.g., Git-${version}-64-bit.tar.bz2) and extract it
2. Run `bash.exe` in the `bin` directory
3. Run `eval "$(curl https://get.x-cmd.com)"` in the opened terminal to complete the installation

## Using x-cmd

### On POSIX Shell (Bash, Zsh)

After successful installation, welcome to read the [Getting Started Guide](/start/get-started.md) ~ This guide will help you quickly master x-cmd's core features.

### On Non-POSIX Shell (Fish, Elvish, Nushell, Xonsh)

After successful installation, run the corresponding command to automatically load x-cmd when opening the target shell:

```bash
x fish --setup
```

This command will add a line of code to load x-cmd in Fish's configuration file.

More Non-POSIX Shell documentation:
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## Windows Package Manager Enhancement

x-cmd provides the following modules to improve the package manager experience:

::::ul
:::li [x scoop](/mod/scoop.md)
An open-source tool manager supported by the scoop community; provides fast software search and proxy/mirror configuration features.
:::
:::li [x choco](/mod/choco.md)
A veteran Windows software tool manager.
:::
:::li [x winget](/mod/winget.md)
A software tool manager officially provided by Microsoft; provides fast software search and proxy/mirror configuration features.
:::
::::

## WSL2 Usage Experience Enhancement

### Better Interaction with Windows in WSL Environment

- If WSL is detected, desktop application behavior will use Windows GUI apps: `x open <file|url>`, `x browse <file|url>` will open Windows' default browser
- The [pwsh module](/mod/pwsh.md) uses PowerShell to implement host information retrieval and management

### wslx and wslr Commands

Starting from v0.5.10, `wslx` and `wslr` commands and the [wsl module](/mod/wsl.md) are provided to improve wsl usage:

```bash
# Run x ls in wsl environment
wslx ls

# Run jq in wsl environment, wslr will load the binpath under wsl default user space
wslr jq
```

## FAQ

:::details [Installing x-cmd with restricted software installation](#no-installation-permission) {open}
If you encounter git for windows installation restrictions during the x-cmd installation process, please refer to the solution in the "No Installation Permission" section.
:::

:::details Why doesn't x-cmd support Busybox-For-Windows? {open}
Currently x-cmd cannot run directly on **Busybox-For-Windows**:
- `busybox for windows` lacks emulation of some system files
- Compatibility would lead to overly complex internal design and reduce engineering quality
- Considering actual user scenarios and the increasing popularity of WSL2, development in this technical direction is temporarily not pursued
:::

:::details x-cmd's Optimization Efforts on Windows {open}
1. Despite Git-Bash performance issues, x-cmd has made adaptations in the theme and other modules to ensure user experience
2. WSL2 provides a nearly perfect Linux experience, and x-cmd operates efficiently on it
3. For Windows users, modules such as [pwsh](/mod/pwsh.md), [scoop](/mod/scoop.md), [winget](/mod/winget.md), [choco](/mod/choco.md) are provided
:::
