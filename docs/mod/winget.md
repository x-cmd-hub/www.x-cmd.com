---
url: /mod/winget.md
---
# x winget

Call the winget installer through the command line in WSL2 or Git Bash terminals to quickly install, update, and manage Windows packages

## Examples

List all installed software

```sh
x winget ls
```

Install 7zip using winget

```sh
x winget install 7zip
```

Set the image source as the domestic image source in China

```sh
x winget mirror set ustc
```

Setting the proxy server parameters to 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x winget mirror](/mod/winget/mirror.md) | Manage the mirror source of winget |
| [x winget install](/mod/winget/install.md) | Install the specified application |
| [x winget proxy](/mod/winget/proxy.md) | Display or change the current proxy used for winget |
| [x winget ls](/mod/winget/ls.md) | List installed software |
| [x winget la](/mod/winget/la.md) | Listed installable software |
| [x winget ddgo](/mod/winget/ddgo.md) | Use DuckDuckGo to search for relevant information on learn.microsoft.com and github.com/microsoft/winget-pkgs |
| [x winget ddgoai](/mod/winget/ddgoai.md) | Using DuckDuckGo and the AI module, summarize and filter relevant information from learn.microsoft.com and github.com/microsoft/winget-pkgs |
| [x winget --](/mod/winget/--.md) | Execute the native winget command |
