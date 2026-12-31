---
url: /pt-br/mod/cosmo/cookbook-1.md
---

# Linguagem C "compile uma vez, rode em qualquer lugar"? Uma solução definitiva para desenvolvedores C | Cosmopolitan

No desenvolvimento de software moderno, **construção e distribuição multiplataforma** sempre foi um problema difícil de resolver por completo. Muitas linguagens e frameworks oferecem capacidades multiplataforma, mas a maioria exige sacrificar performance ou depender de ambientes de runtime grandes. C/C++, como linguagens de sistema de alta performance, são insubstituíveis no controle de baixo nível e na eficiência de execução, mas exigem processos tediosos de compilação e empacotamento multiplataforma ao construir e distribuir.

A **Cosmopolitan C Library** (abreviada como Cosmopolitan ou Cosmo) nasceu nesse contexto. Desenvolvida por Justine Tunney, seu objetivo é compilar programas C em um formato de binário especial — o APE (Actually Portable Executable). Arquivos nesse formato rodam nativamente em **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD e até em BIOS**, concretizando de verdade o "compile uma vez, rode em qualquer lugar".

## O valor central do Cosmopolitan

O Cosmopolitan resolve principalmente os seguintes problemas:

::::ul
:::li **Distribuição unificada**: o desenvolvedor precisa montar apenas um arquivo binário que roda direto em vários sistemas operacionais, reduzindo o custo de manter sistemas de build multiplataforma.
:::
:::li **Zero dependências**: sem máquina virtual nem interpretador, gerando binários nativos mais leves e eficientes.
:::
:::li **Garantia de performance**: em comparação com outras implementações de libc, o Cosmopolitan adota otimização vetorizada em bibliotecas básicas como o tratamento de strings, e ferramentas CLI comuns podem chegar a ter performance ainda maior.
:::
::::

## Executando aplicativos Cosmopolitan

Para baixar a barreira de uso do Cosmopolitan, o **x-cmd** oferece o módulo `x cosmo`, que reúne em um só lugar a execução, a instalação e o gerenciamento de aplicativos compilados com Cosmopolitan. Em vez de baixar e chamar arquivos APE na mão, `x cosmo` fica mais próximo do jeito que se usa no dia a dia e permite experimentar e gerenciar aplicativos Cosmo rapidamente.

### 1. Execução básica

O uso mais simples do `x cosmo` é rodar direto um aplicativo compilado com Cosmopolitan. Por exemplo, para rodar o Lua:

```bash
x cosmo lua [args]
```

Nessa hora, se for a primeira execução, a ferramenta baixa automaticamente o loader APE, guarda em cache localmente e roda direto. Você não precisa se preocupar com o formato de binário por baixo nem com incompatibilidades.

Você também pode escolher o programa a rodar no modo interativo:

```bash
x cosmo
```

Depois de entrar na interface TUI, você escolhe pelo teclado o aplicativo Cosmo que quer rodar.


### 2. Instalação e implantação

Diferente de simplesmente rodar, o `x cosmo` também instala programas em diretórios indicados ou no PATH para usar a longo prazo.

::::ul
:::li Instalar o Lua em um diretório indicado:

```bash
x cosmo -i lua ~/tools
```

Com isso, o executável do Lua fica em `~/tools`.
:::

:::li Escolher o diretório de instalação no PATH e instalar o `make`:

```bash
x cosmo -i make
```

A ferramenta lista interativamente todos os diretórios do PATH. Depois que você escolhe um diretório, o programa instala o `make` automaticamente, pronto para usar.
:::
::::

Essa abordagem é especialmente boa para ambientes de equipe, em que os desenvolvedores implantam rápido um lote de ferramentas comuns nas máquinas de desenvolvimento ou em contêineres.


### 3. Gerenciamento do ambiente global

O `x cosmo` traz uma funcionalidade parecida com a de um gerenciador de pacotes, permitindo adicionar ou remover aplicativos do ambiente global.

::::ul
:::li Adicionar a ferramenta ao ambiente global:

```bash
x cosmo --use lua
```
:::

:::li Remover do ambiente global:

```bash
x cosmo --unuse lua
```
:::
::::

Dessa forma, você ativa ou desativa um aplicativo em todo o sistema sem mexer manualmente no PATH.


### 4. Localização de programas e consulta de informações

::::ul
:::li Consultar o caminho de instalação de um aplicativo:

```bash
x cosmo --which lua
```
:::

:::li Ver todos os aplicativos disponíveis interativamente:

```bash
x cosmo --ls
```
:::

:::li Listar todos os aplicativos Cosmo suportados:

```bash
x cosmo --ll
```
:::

:::li Ver as informações do autor do Cosmopolitan:

```bash
x cosmo --author
```
:::
::::

Esses recursos fazem do `x cosmo` ao mesmo tempo um executor de ferramentas e um "índice de aplicativos Cosmo", ajudando a localizar e entender aplicativos rapidamente.


### 5. Exemplos de cenários de uso

::::ul
:::li **Experimentar rapidamente aplicativos multiplataforma**: quem está começando pode simplesmente rodar `x cosmo <bin>` para experimentar um programa multiplataforma sem dependências.
:::
:::li **Ambiente de desenvolvimento de equipe**: a equipe pode usar `x cosmo -i` para instalar ferramentas em lote (como `make`, `vim`, `lua`), evitando inconsistências de ambiente por causa das diferenças entre sistemas operacionais.
:::
:::li **Uso temporário de uma ferramenta**: para programas usados de vez em quando, você ativa globalmente com `x cosmo --use` e desativa com `x cosmo --unuse`, evitando poluir o ambiente.
:::
:::li **Ambientes de contêiner e CI/CD**: ao montar imagens de contêiner ou pipelines de CI/CD, instale os binários direto com `x cosmo`, reduzindo as camadas de dependência e deixando a imagem mais leve.
:::
::::

## Cenários típicos de aplicação

1. **Distribuição multiplataforma**
   Os aplicativos Cosmo compilados pelo desenvolvedor podem ser entregues direto ao usuário. Com o gerenciamento do `x cosmo`, não é preciso distinguir sistemas operacionais, o que reduz muito o custo de publicação e manutenção.

2. **Pesquisa e educação**
   Professores distribuem ferramentas experimentais rapidamente com `x cosmo`, garantindo que os alunos tenham resultados de execução iguais em sistemas diferentes.

3. **Operações e resposta a emergências**
   A equipe de operações instala rápido as ferramentas necessárias (como `curl`, `vim`) em diferentes plataformas com `x cosmo`, sem lidar com problemas complexos de dependência — útil em cenários de emergência.
