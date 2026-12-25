---
url: /pt-pt/mod/cosmo/cookbook-1.md
---

# Linguagem C "compila uma vez, executa em qualquer lugar"? Uma solução definitiva para desenvolvedores C | Cosmopolitan

No desenvolvimento de software moderno, **construção e distribuição multiplataforma** sempre foi um problema difícil de resolver por completo. Muitas linguagens e frameworks oferecem capacidades multiplataforma, mas a maioria exige sacrificar desempenho ou depender de ambientes de runtime grandes. C/C++, como linguagens de sistema de alta desempenho, são insubstituíveis no controlo de baixo nível e na eficiência de execução, mas exigem processos tediosos de compilação e empacotamento multiplataforma ao construir e distribuir.

A **Cosmopolitan C Library** (abreviada como Cosmopolitan ou Cosmo) nasceu nesse contexto. Desenvolvida por Justine Tunney, o seu objetivo é compilar programas C num formato de binário especial — o APE (Actually Portable Executable). ficheiros nesse formato executam nativamente em **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD e até em BIOS**, concretizando de verdade o "compila uma vez, executa em qualquer lugar".

## O valor central do Cosmopolitan

O Cosmopolitan resolve principalmente os seguintes problemas:

::::ul
:::li **Distribuição unificada**: o desenvolvedor precisa de montar apenas um ficheiro binário que executa direto em vários sistemas operativos, reduzindo o custo de manter sistemas de build multiplataforma.
:::
:::li **Zero dependências**: sem máquina virtual nem interpretador, gerando binários nativos mais leves e eficientes.
:::
:::li **Garantia de desempenho**: em comparação com outras implementações de libc, o Cosmopolitan adota otimização vetorizada em bibliotecas básicas como o tratamento de strings, e ferramentas CLI comuns podem chegar a ter desempenho ainda maior.
:::
::::

## Executar aplicações Cosmopolitan

Para baixar a barreira de uso do Cosmopolitan, o **x-cmd** oferece o módulo `x cosmo`, que reúne num só lugar a execução, a instalação e a gestão de aplicações compilados com Cosmopolitan. Em vez de descarregar e chamar ficheiros APE na mão, `x cosmo` fica mais próximo do jeito que se usa no dia a dia e permite experimentar e gerir aplicações Cosmo rapidamente.

### 1. Execução básica

O uso mais simples do `x cosmo` é executar direto uma aplicação compilada com Cosmopolitan. Por exemplo, para executar o Lua:

```bash
x cosmo lua [args]
```

Nessa hora, se for a primeira execução, a ferramenta descarrega automaticamente o loader APE, guarda em cache localmente e executa direto. Tu não precisas se preocupar com o formato de binário por baixo nem com incompatibilidades.

Tu também podes escolher o programa a executar no modo interativo:

```bash
x cosmo
```

Depois de entrar na interface TUI, tu escolhes pelo teclado a aplicação Cosmo que quer executar.


### 2. Instalação e implantação

Diferente de simplesmente executar, o `x cosmo` também instala programas em diretórios indicados ou no PATH para usar a longo prazo.

::::ul
:::li Instalar o Lua num diretório indicado:

```bash
x cosmo -i lua ~/tools
```

Com isso, o executável do Lua fica em `~/tools`.
:::

:::li Escolher o diretório de instalação no PATH e instalar o `make`:

```bash
x cosmo -i make
```

A ferramenta lista interativamente todos os diretórios do PATH. Depois que tu escolhes um diretório, o programa instala o `make` automaticamente, pronto para usar.
:::
::::

Essa abordagem é especialmente boa para ambientes de equipa, em que os desenvolvedores implantam rápido um lote de ferramentas comuns nas máquinas de desenvolvimento ou em contentores.


### 3. Gestão do ambiente global

O `x cosmo` traz uma funcionalidade parecida com a de um gestor de pacotes, permitindo adicionar ou remover aplicações do ambiente global.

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

Dessa forma, tu ativas ou desativa uma aplicação em todo o sistema sem mexer manualmente no PATH.


### 4. Localização de programas e consulta de informações

::::ul
:::li Consultar o caminho de instalação de uma aplicação:

```bash
x cosmo --which lua
```
:::

:::li Ver todos as aplicações disponíveis interativamente:

```bash
x cosmo --ls
```
:::

:::li Listar todos as aplicações Cosmo compatíveis:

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

Esses recursos fazem do `x cosmo` ao mesmo tempo um executor de ferramentas e um "índice de aplicações Cosmo", ajudando a localizar e entender aplicações rapidamente.


### 5. Exemplos de cenários de uso

::::ul
:::li **Experimentar rapidamente aplicações multiplataforma**: quem está a começar pode simplesmente executar `x cosmo <bin>` para experimentar um programa multiplataforma sem dependências.
:::
:::li **Ambiente de desenvolvimento de equipa**: a equipa pode usar `x cosmo -i` para instalar ferramentas em lote (como `make`, `vim`, `lua`), evitando inconsistências de ambiente por causa das diferenças entre sistemas operativos.
:::
:::li **Uso temporário de uma ferramenta**: para programas usados de vez em quando, tu ativas globalmente com `x cosmo --use` e desativa com `x cosmo --unuse`, evitando poluir o ambiente.
:::
:::li **Ambientes de contentor e CI/CD**: ao montar imagens de contentor ou pipelines de CI/CD, instala os binários direto com `x cosmo`, reduzindo as camadas de dependência e deixando a imagem mais leve.
:::
::::

## Cenários típicos de aplicação

1. **Distribuição multiplataforma**
   As aplicações Cosmo compilados pelo desenvolvedor podem ser entregues direto ao utilizador. Com a gestão do `x cosmo`, não é preciso distinguir sistemas operativos, o que reduz muito o custo de publicação e manutenção.

2. **Pesquisa e educação**
   Professores distribuem ferramentas experimentais rapidamente com `x cosmo`, garantindo que os alunos tenham resultados de execução iguais em sistemas diferentes.

3. **Operações e resposta a emergências**
   A equipa de operações instala rápido as ferramentas necessárias (como `curl`, `vim`) em diferentes plataformas com `x cosmo`, sem lidar com problemas complexos de dependência — útil em cenários de emergência.
