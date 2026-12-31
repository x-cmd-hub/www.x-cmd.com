---
url: /pt-br/mod/scoop/cookbook-1.md
---

# x scoop - Experiência aprimorada com o Scoop

## Introdução

O `x scoop` é uma ferramenta aprimorada de gerenciamento de pacotes do Windows baseada no Scoop. O próprio Scoop é um gerenciador de pacotes poderoso, parecido com o apt ou o yum do Linux, mas o `x scoop` o melhora para torná-lo mais amigável e eficiente.

## Principais recursos

::::ul
:::li Download automático
O `x scoop` simplifica os processos de instalação, atualização e desinstalação do Scoop sem precisar alternar entre terminais diferentes
:::

:::li Aumento de eficiência
Integra o `scoop-search`, melhorando significativamente a velocidade de busca de softwares e ampliando muito a experiência do usuário
:::

:::li Configuração de mirror
Configuração em um clique de mirrors chineses (ex.: Gitee) para acelerar as velocidades de download, especialmente para os usuários na China continental
:::

:::li Completion poderoso
Oferece completion de comandos inteligente para a entrada rápida de comandos
:::

:::li Suporte a proxy
Configure e use proxies de rede com facilidade para contornar restrições de rede
:::

:::li Extensões multifuncionais
Oferece subcomandos ricos, como `x scoop qs` (busca rápida), `x scoop ls` (lista os apps instalados), `x scoop config` (gerenciamento de configuração) etc.
:::

:::li Integração com a busca do DuckDuckGo
Use o DuckDuckGo com praticidade para buscar materiais relacionados ao Scoop
:::

:::li Busca assistida por IA
Combina com o módulo de IA para resumir e filtrar os resultados de busca, fornecendo informações mais precisas
:::
::::

## Início rápido

### Instalação

Primeiro, você precisa instalar o Scoop. Para as instruções específicas de instalação, consulte a documentação oficial do Scoop. Depois de instalado, você já pode usar o `x scoop`.

### Uso básico

Aqui estão alguns comandos `x scoop` comumente usados:

::::ul
:::li Instalar programas
`x scoop install <package>` ex.: `x scoop install 7zip`
:::

:::li Atualizar programas
`x scoop update <package>` ou `x scoop update` para atualizar todos os programas
:::

:::li Desinstalar programas
`x scoop uninstall <package>`
:::

:::li Listar os programas instalados
`x scoop ls` ou `x scoop list`
:::

:::li Buscar programas
`x scoop search <keyword>` ou use o mais rápido `x scoop qs <keyword>`
:::

:::li Ver informações de um programa
`x scoop info <package>`
:::

:::li Listar todos os programas instaláveis
`x scoop la`
:::

:::li Gerenciar mirrors
`x scoop mirror set gitee` (definir o mirror do Gitee)
:::

:::li Configurar o proxy
`x scoop config proxy http://your_proxy:port`
:::

:::li Habilitar/desabilitar o aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li Usar a busca do DuckDuckGo
`x scoop : <keyword>` (ex.: `x scoop : 7zip`)
:::

:::li Usar a busca assistida por IA
`x scoop :: <keyword>` (ex.: `x scoop :: bucket`)
:::
::::

### Uso avançado

#### Usando arquivos de configuração

O `x scoop` suporta arquivos de configuração. Você pode gerenciar as configurações pelo comando `x scoop config`, como definir proxies, mirrors etc.

#### Usando Buckets diferentes

O Scoop suporta múltiplos Buckets (fontes de software). Você pode adicionar novos Buckets com `x scoop bucket add <bucket>` e então instalar programas do novo Bucket. Por exemplo: `x scoop bucket add extras`

#### Executar comandos nativos do Scoop

Se precisar executar comandos nativos do Scoop, use `x scoop -- <scoop command>`. Por exemplo: `x scoop -- bucket list`

## Exemplos

::::ul
:::li Instalar o 7zip usando o mirror do Gitee
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li Instalar programas usando proxy
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li Busca rápida pelo VSCode
```bash
x scoop qs vscode
```
:::

:::li Usar o DuckDuckGo para buscar Buckets do Scoop
```bash
x scoop : bucket
```
:::

:::li Usar a IA para resumir as informações dos Buckets do Scoop
```bash
x scoop :: bucket
```
:::
::::

## Resumo

O `x scoop` simplifica bastante o uso do Scoop e oferece muitos recursos adicionais, melhorando a eficiência e a experiência do usuário. Seja você iniciante ou usuário experiente, pode tirar proveito dele. Para mais informações, visite o [site oficial do x-cmd](https://x-cmd.com).
