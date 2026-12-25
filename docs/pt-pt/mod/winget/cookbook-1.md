---
url: /pt-pt/mod/winget/cookbook-1.md
---

# x winget - Gestor de pacotes do Windows eficiente

## Introdução

O módulo `x winget` oferece uma solução eficiente de gestão de pacotes para desenvolvedores e administradores de sistema no Windows. Ele executa em terminais como WSL2 ou Git Bash, permitindo que tu uses a ferramenta de linha de comandos `winget` para instalar, atualizar e desinstalar programas do Windows sem abrir o PowerShell. O `x winget` simplifica o fluxo de trabalho de gestão de pacotes do Windows, melhora a eficiência e deixa-te mais focado nas tarefas de desenvolvimento.

## Principais recursos

O `x winget` oferece os seguintes recursos principais:

::::ul
:::li Integração fluida
Usa comandos do winget diretamente em terminais WSL2 ou Git Bash, sem trocar de terminal
:::

:::li Integração com os comandos do winget
Invoca diretamente os comandos do winget para instalar, atualizar e desinstalar programas com rapidez
:::

:::li Configuração de fonte de mirror
Configuração de fonte de mirror embebida para utilizadores na China continental, com troca num clique para mirrors chineses (como a USTC) para acelerar a velocidade de download
:::

:::li Auto-completion poderoso
Oferece auto-completion de comandos e parâmetros para melhorar a experiência de uso
:::

:::li Configuração de proxy
Tem suporte à definição de servidores proxy para uso em ambientes de rede restritos
:::

:::li Funcionalidade de pesquisa
Integra a pesquisa do DuckDuckGo para encontrar informações de software. Oferece dois modos de pesquisa:
- `x winget : <keyword>`: procura palavras-chave em learn.microsoft.com e github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: usa o DuckDuckGo e o módulo de IA para resumir e filtrar os resultados da pesquisa
:::
::::

## Início rápido

### Instalar software

Usa o comando `install` ou `add` para instalar software:

```bash
x winget install 7zip
```

Isso instala o 7-Zip usando o `winget`. Tu podes adicionar o parâmetro `-i` ou `--installed` para listar os softwares instalados, e o parâmetro `-a` ou `--all` para listar todos os softwares disponíveis.

### Gerir as fontes de mirror

Usa o comando `mirror` para gerir as fontes de mirror do `winget`:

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

### Definir o proxy

Usa o comando `proxy` para definir o proxy do `winget`:

- Definir o proxy:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Definir um proxy temporário (válido apenas para o shell atual):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Listar os softwares instalados

Usa o comando `ls` ou `list` para listar os softwares instalados:

```bash
x winget ls
x winget ls -i # Equivalente a x winget ls --installed
```

Usa o comando `la` para listar todos os softwares disponíveis:

```bash
x winget la
```

### Usar a pesquisa do DuckDuckGo

Usa os comandos `:` ou `::` para procurar no DuckDuckGo:

- Pesquisa simples:

```bash
x winget : 7zip
```

- Pesquisa assistida por IA:

```bash
x winget :: "winget source"
```

### Executar comandos nativos do winget

Usa `--` para executar comandos nativos do `winget`:

```bash
x winget -- search notepad++
```

## Resumo

O módulo `x winget` oferece uma interface simples e poderosa para gerir pacotes do Windows. Com os seus recursos, tu geres software no teu sistema Windows de forma mais eficiente. Para mais informações, visita [https://x-cmd.com](https://x-cmd.com).
