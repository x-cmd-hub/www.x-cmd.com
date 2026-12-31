---
url: /pt-br/start/get-started.md
---

# Início rápido 🚀

Boas-vindas ao **X-CMD**!
O X-CMD é um conjunto de ferramentas de **linha de comando** compacto e ao mesmo tempo poderoso:

::::ul
:::li 🧩 Módulos integrados
**Mais de 100 módulos funcionais** do x-cmd, cobrindo gerenciamento de arquivos, ferramentas de rede, apoio ao desenvolvimento e muito mais
:::
:::li 📦 Gerenciador de pacotes
Gerenciador de pacotes integrado com **mais de 500 ferramentas**, sem precisar de root
:::
:::li ☁️ Suporte a IA
**Serviços em nuvem e módulos de IA** integrados, para acessar grandes modelos de linguagem em um clique
:::
::::

## Três passos para começar

:::::ol
::::li Passo 1 · Instalar o X-CMD

Rode o comando a seguir no seu terminal:

```sh
eval "$(curl https://get.x-cmd.com)"
```

A instalação faz automaticamente:
- ✅ Baixa e instala em `~/.x-cmd.root`
- ✅ Cria os diretórios necessários
- ✅ Atualiza o `arquivo rc` (por exemplo, `~/.bashrc`) para carregar o comando `x`

:::tip Após a instalação
Comece a usar o comando `x` direto, por exemplo:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 Para mais métodos de instalação, veja o [Guia de Instalação](/pt-br/start/.md) e o [Início rápido do x-install](/pt-br/install/get-started.md)
::::

::::li Passo 2 · Autocompletar

O X-CMD já vem com autocompletar por padrão:
- Aperte <kbd>Tab</kbd> para completar comandos e opções
- Se adapta automaticamente a prompts em chinês/inglês
- Os recursos são atualizados junto com o X-CMD

Atualize manualmente os recursos de completamento:

```sh
x advise man update
```
::::

::::li Passo 3 · Domine a linha de comando

**🎨 Deixe o terminal mais bonito** Experimente mais de 130 temas de prompt:

```sh
x theme use dracula
```

**🌐 Teste a rede** Saída de `ping` mais intuitiva:

```sh
x ping bing.com
```

**📦 Instale ferramentas** Instale o Python sem root:

```sh
x env use python
```

**🤖 Use IA** Chame Gemini / OpenAI / DeepSeek / Grok / Ollama e outros LLMs:

```sh
# Inicialização interativa
x chat --init

# Envia requisições ao LLM
@ "Como configurar um MySQL persistente no Docker?"
```
::::
:::::

## Atualizar e desinstalar

::::ul
:::li Atualizar o X-CMD
```sh
x upgrade
```
:::
:::li Desinstalar o X-CMD
```sh
x uninstall self
```
:::
::::

## Próximos passos

💡 **Explore mais**:

::::ul
:::li [Busca de módulos](/pt-br/mod/.md)
Navegue por mais de 100 módulos funcionais e combine-os como peças de construção
:::
:::li [Busca de pacotes do x-cmd](/pt-br/pkg/.md)
Descubra mais de 500 ferramentas binárias verificadas quanto à segurança
:::
:::li [Busca de comandos de instalação](/pt-br/install/.md)
Coleção de métodos de instalação para gerenciadores de pacotes do sistema e ferramentas de terceiros
:::
::::

## Perguntas frequentes

:::details Conflito com o Carapace {open}

**Conflito**: o autocompletar do comando `x` embutido no Carapace sobrepõe o autocompletar do próprio x-cmd.

**Solução**: em `~/.zshrc`, `~/.bashrc` ou `elvish.rc`, garanta que o x-cmd seja carregado depois do carapace.

Mais informações: `x advise addon -h` e `x advise autoload -h`
:::

:::details Conflito com o plugin do Zinit {open}

**Conflito**: o Zinit inclui um plugin chamado `x` para extração de arquivos, que conflita com o x-cmd.

**Solução**:
1. Desative o plugin `x` do Zinit
2. Renomeie o plugin `x` do Zinit
3. Em `~/.zshrc`, garanta que o x-cmd seja carregado depois do `zinit`

**Planos futuros**: estamos estudando permitir que os usuários personalizem os aliases do x-cmd, mas isso exige um esforço grande e vai levar tempo.
:::

:::details Conflito com o comando `X` do X.org/Xquartz {open}

**Conflito**: no macOS e em outros sistemas de arquivos que não distinguem maiúsculas de minúsculas, o comando `X` do `X.org/Xquartz` pode ser chamado com `x` minúsculo e acabar conflitando com o x-cmd.

**Avaliação do impacto**: normalmente mínima. O executável do x-cmd se chama `x-cmd`; sem o ambiente do x-cmd carregado, chamar `X` aponta para o `X.org`. Só quando scripts usam explicitamente `x` minúsculo e o ambiente do x-cmd está carregado é que o x-cmd pode acabar sendo chamado sem querer.

**Solução**: use o comando mais explícito `Xquartz` nos scripts. (`X` é na verdade um symlink para `Xquartz`.)
:::
