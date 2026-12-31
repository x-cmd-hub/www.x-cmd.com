---
url: /pt-br/mod/starship/cookbook-1.md
---

# x starship - Embeleze seu terminal

## Prévia interativa de temas do terminal

O `x starship` é um módulo aprimorado criado para o [starship](https://starship.rs). Basta executar o comando abaixo para abrir um APP interativo que mostra uma prévia de vários temas de terminal.

```sh
x starship
```

![x starship](/pt-br/image/mod/starship.1_1.webp)

::: tip
No APP interativo, o lado esquerdo mostra os nomes dos temas e o lado direito mostra os estilos de efeito do tema. Depois de selecionar com Enter, você pode escolher usar o tema de terminal especificado
:::

## Ver o tema em uso

O comando abaixo mostra o tema de terminal atualmente em uso:

```sh
x starship current
```

![x starship current](/pt-br/image/mod/starship.1_2.webp)

## Definir um tema

O módulo `x starship` tem vários temas de terminal embutidos. Você pode usar o comando `x starship ls` para ver todos os temas disponíveis.

Se quiser trocar o tema do terminal, use o comando `x starship use` para aplicar um novo tema no ambiente global:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## Use temas diferentes em ambientes diferentes

O `x starship` permite especificar temas diferentes para ambientes de terminal diferentes, o que facilita para o usuário distinguir os ambientes.

```sh
# Definir o tema jetpack no terminal do VSCode
x starship use --vscode jetpack

# Definir o tema pastel-powerline no Windows Terminal
x starship use --windows pastel-powerline
```

Você também pode definir temas diferentes para diferentes ambientes de shell.

```sh
# Definir o tema 'pastel-powerline' no ambiente PowerShell
x starship use --shell powershell pastel-powerline

# Definir o tema 'jetpack' no ambiente Fish Shell
x starship use --shell fish jetpack
```

## Personalizar o tema do terminal

O módulo `x starship` permite temas de terminal personalizados pelo usuário. Você pode criar seus próprios temas de terminal e aplicá-los com o comando `x starship use`.

```sh
x starship use /path/to/my-theme.json
```

::: info
O x starship suporta arquivos de tema personalizados no formato JSON
:::

---
[Mais] Para mais informações sobre o módulo starship, visite o site oficial do x-cmd - x-cmd.com/mod/starship
