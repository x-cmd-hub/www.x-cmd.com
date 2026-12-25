---
url: /pt-pt/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - Embeleze o teu terminal

## Prévia interativa de temas do terminal

O `x ohmyposh` é um módulo melhorado criado para o [oh-my-posh](https://ohmyposh.dev). Basta executar o comando abaixo para abrir uma aplicação interativa que mostra uma prévia de vários temas de terminal.

```sh
x ohmyposh
```

![x ohmyposh](/pt-pt/image/mod/ohmyposh.1_1.webp)

::: tip
Na aplicação interativa, o lado esquerdo mostra os nomes dos temas e o lado direito mostra os estilos de efeito do tema. Depois que o utilizador seleciona e pressiona Enter, ele pode escolher usar o tema de terminal especificado
:::

## Ver o tema em uso

O comando abaixo mostra o tema de terminal atualmente em uso:
```sh
x ohmyposh current
```

![x ohmyposh current](/pt-pt/image/mod/ohmyposh.1_2.webp)

## Definir um tema

O módulo `x ohmyposh` tem `120+` temas de terminal embebidos. Tu podes usar o comando `x ohmyposh ls` para ver todos os temas disponíveis.

Se quiseres trocar o tema do terminal, usa o comando `x ohmyposh use` para aplicar um novo tema no ambiente global:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## Usa temas diferentes em ambientes diferentes

O `x ohmyposh` permite especificar temas de terminal diferentes para ambientes diferentes, o que facilita para o utilizador distinguir os ambientes.

```sh
# Definir o uso do tema half-life no terminal do VSCode
x ohmyposh use --vscode half-life

# Definir o uso do tema blueish no Windows Terminal
x ohmyposh use --windows blueish
```

Tu também podes definir temas diferentes para diferentes ambientes de shell.
```sh
# Definir o uso do tema 'montys' no ambiente PowerShell
x ohmyposh use --shell powershell montys

# Definir o uso do tema 'half-life' no ambiente Fish Shell
x ohmyposh use --shell fish half-life
```

## Personalizar o tema do terminal

O módulo `x ohmyposh` permite temas de terminal personalizados pelo utilizador. Tu podes criar os teus próprios temas de terminal e usar o comando `x ohmyposh use` para aplicar temas personalizados.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
O x ohmyposh tem suporte a ficheiros de tema personalizados no formato JSON
:::

---
[Mais] Para saber mais sobre o módulo ohmyposh, visita o site oficial do x-cmd - x-cmd.com/mod/ohmyposh
