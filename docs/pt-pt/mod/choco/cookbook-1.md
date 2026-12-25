---
url: /pt-pt/mod/choco/cookbook-1.md
---

# x choco - Simplifique a gestão de pacotes do Windows usando o Chocolatey

## Introdução

O módulo `x choco` é uma ferramenta de linha de comandos desenhada para desenvolvedores e administradores de sistemas Windows. Ele apoia-se no poderoso gestor de pacotes Chocolatey para simplificar a instalação, a atualização e a desinstalação de software no Windows. O `x choco` executa em ambientes como WSL2 ou Git Bash sem precisar trocar para o PowerShell, o que melhora a eficiência do trabalho.


## Principais recursos

O `x choco` oferece os seguintes recursos principais:

::::ul

::: li **Instalação de pacotes**
Usa `install` para pacotes dos repositórios do Chocolatey ou para ficheiros `nuspec` / `nupkg` locais.

```bash
# Instalar o pacote a partir da fonte do Chocolatey
x choco install <package_name>

# Instalar a partir de um ficheiro nuspec local
x choco install <path/to/nuspec>

# Instalar a partir de um ficheiro nupkg local
x choco install <path/to/nupkg>
```
:::

::: li **Desinstalação**
Usa `uninstall` para remover um ou vários pacotes (ou `all` — usa com cuidado).

```bash
# Desinstalar um único pacote
x choco uninstall <package_name>

# Desinstalar vários pacotes
x choco uninstall <package_name1> <package_name2> ...

# Desinstalar todos os pacotes (usa com cuidado!)
x choco uninstall all
```
:::

::: li **Configuração de proxy**
`x choco proxy` configura proxies HTTP/HTTPS para redes restritas.

```bash
# Configurar o proxy (exemplo)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **Execução elevada**
Usa `x choco admin` quando uma operação do Chocolatey precisar executar como administrador.

```bash
# Instalar o pacote com privilégios de administrador
x choco admin install <package_name>
```
:::

::: li **Repasse para o `choco` nativo**
`x choco -- <choco_command>` repassa o comando para a CLI original do Chocolatey, cobrindo todos os recursos.

```bash
# Executar o comando nativo choco search
x choco -- search <keyword>
```
:::

::::


## Uso avançado

### ficheiros de configuração

(Esta secção pode ser complementada com explicações sobre ficheiros de configuração, como configurar as fontes predefinidas e como gerir vários ficheiros de configuração para ambientes diferentes.)


### Sugestões de completar

O `x choco` oferece a funcionalidade de completar comandos, o que facilita a entrada rápida de comandos e parâmetros pelos utilizadores. (Esta secção pode ser complementada com instruções sobre como ativar as sugestões de completar.)


## Exemplos de uso

Aqui vão alguns exemplos de uso do `x choco`:

::::ul

::: li Instalar o Git

```bash
x choco install git
```
:::

::: li Desinstalar o Node.js

```bash
x choco uninstall nodejs
```
:::

::: li Procurar pacotes que contenham "python"

```bash
x choco -- search python
```
:::

::: li Atualizar o Chocolatey com privilégios de administrador

```bash
x choco admin upgrade chocolatey
```
:::

::::


## Resumo

O módulo `x choco` melhora muito a eficiência da gestão de pacotes em sistemas Windows ao simplificar o uso do Chocolatey. Ele é fácil de usar, poderoso e ideal para desenvolvedores Windows e administradores de sistema. Visita [https://x-cmd.com](https://x-cmd.com) para mais informações.
