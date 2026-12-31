---
url: /pt-br/mod/winget/cookbook-1.md
---

# x winget - Gerenciador de pacotes do Windows eficiente

## Introdução

O módulo `x winget` oferece uma solução eficiente de gerenciamento de pacotes para desenvolvedores e administradores de sistema no Windows. Ele roda em terminais como WSL2 ou Git Bash, permitindo que você use a ferramenta de linha de comando `winget` para instalar, atualizar e desinstalar programas do Windows sem abrir o PowerShell. O `x winget` simplifica o fluxo de trabalho de gerenciamento de pacotes do Windows, melhora a eficiência e deixa você mais focado nas tarefas de desenvolvimento.

## Principais recursos

O `x winget` oferece os seguintes recursos principais:

::::ul
:::li Integração fluida
Use comandos do winget diretamente em terminais WSL2 ou Git Bash, sem trocar de terminal
:::

:::li Integração com os comandos do winget
Invoque diretamente os comandos do winget para instalar, atualizar e desinstalar programas com rapidez
:::

:::li Configuração de fonte de mirror
Configuração de fonte de mirror embutida para usuários na China continental, com troca em um clique para mirrors chineses (como a USTC) para acelerar a velocidade de download
:::

:::li Auto-completion poderoso
Oferece auto-completion de comandos e parâmetros para aprimorar a experiência de uso
:::

:::li Configuração de proxy
Suporta a definição de servidores proxy para uso em ambientes de rede restritos
:::

:::li Funcionalidade de busca
Integra a busca do DuckDuckGo para encontrar informações de software. Oferece dois modos de busca:
- `x winget : <keyword>`: busca palavras-chave em learn.microsoft.com e github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: usa o DuckDuckGo e o módulo de IA para resumir e filtrar os resultados da busca
:::
::::

## Início rápido

### Instalando software

Use o comando `install` ou `add` para instalar software:

```bash
x winget install 7zip
```

Isso instala o 7-Zip usando o `winget`. Você pode adicionar o parâmetro `-i` ou `--installed` para listar os softwares instalados, e o parâmetro `-a` ou `--all` para listar todos os softwares disponíveis.

### Gerenciando as fontes de mirror

Use o comando `mirror` para gerenciar as fontes de mirror do `winget`:

- Definir a fonte de mirror da USTC:

```bash
x winget mirror set ustc
```

- Listar todas as fontes de mirror disponíveis:

```bash
x winget mirror ls
```

- Mostrar a fonte de mirror atual:

```bash
x winget mirror current
```

- Remover a fonte de mirror:

```bash
x winget mirror unset ustc  # Remover o mirror da USTC
x winget mirror unset all   # Redefinir à força todas as fontes de mirror
```

### Definindo o proxy

Use o comando `proxy` para definir o proxy do `winget`:

- Definir o proxy:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Definir um proxy temporário (válido apenas para o shell atual):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Listando os softwares instalados

Use o comando `ls` ou `list` para listar os softwares instalados:

```bash
x winget ls
x winget ls -i # Equivalente a x winget ls --installed
```

Use o comando `la` para listar todos os softwares disponíveis:

```bash
x winget la
```

### Usando a busca do DuckDuckGo

Use os comandos `:` ou `::` para buscar no DuckDuckGo:

- Busca simples:

```bash
x winget : 7zip
```

- Busca assistida por IA:

```bash
x winget :: "winget source"
```

### Executando comandos nativos do winget

Use `--` para executar comandos nativos do `winget`:

```bash
x winget -- search notepad++
```

## Resumo

O módulo `x winget` oferece uma interface simples e poderosa para gerenciar pacotes do Windows. Com seus recursos, você gerencia software no seu sistema Windows de forma mais eficiente. Para mais informações, visite [https://x-cmd.com](https://x-cmd.com).
