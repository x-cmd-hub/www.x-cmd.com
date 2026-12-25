---
url: /pt-pt/start/get-started.md
---

# Início rápido 🚀

Boas-vindas ao **X-CMD**!
O X-CMD é um conjunto de ferramentas de **linha de comandos** compacto e ao mesmo tempo poderoso:

::::ul
:::li 🧩 Módulos integrados
**Mais de 100 módulos funcionais** do x-cmd, cobrindo gestão de ficheiros, ferramentas de rede, apoio ao desenvolvimento e muito mais
:::
:::li 📦 Gestor de pacotes
Gestor de pacotes integrado com **mais de 500 ferramentas**, sem precisar de root
:::
:::li ☁️ Suporte a IA
**Serviços em nuvem e módulos de IA** integrados, para aceder à grandes modelos de linguagem num clique
:::
::::

## Três passos para começar

:::::ol
::::li Passo 1 · Instalar o X-CMD

Executa o comando seguinte no teu terminal:

```sh
eval "$(curl https://get.x-cmd.com)"
```

A instalação faz automaticamente:
- ✅ Descarrega e instala em `~/.x-cmd.root`
- ✅ Cria os diretórios necessários
- ✅ Atualiza o ficheiro rc (por exemplo, `~/.bashrc`) para carregar o comando `x`

:::tip Após a instalação
Começa a usar o comando `x` diretamente, por exemplo:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 Para mais métodos de instalação, consulta o [Guia de Instalação](/pt-pt/start/.md) e o [Início rápido do x-install](/pt-pt/install/get-started.md)
::::

::::li Passo 2 · Autocompletar

O X-CMD já vem com autocompletar por defeito:
- Prime <kbd>Tab</kbd> para completar comandos e opções
- Adapta-se automaticamente a prompts em chinês/inglês
- Os recursos são atualizados junto com o X-CMD

Atualiza manualmente os recursos de conclusão:

```sh
x advise man update
```
::::

::::li Passo 3 · Domina a linha de comandos

**🎨 Deixa o terminal mais bonito** Experimenta mais de 130 temas de prompt:

```sh
x theme use dracula
```

**🌐 Testa a rede** Saída de `ping` mais intuitiva:

```sh
x ping bing.com
```

**📦 Instala ferramentas** Instala o Python sem root:

```sh
x env use python
```

**🤖 Usa IA** Chama Gemini / OpenAI / DeepSeek / Grok / Ollama e outros LLMs:

```sh
# Iniciação interativa
x chat --init

# Envia pedidos ao LLM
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

💡 **Explora mais**:

::::ul
:::li [Pesquisa de módulos](/pt-pt/mod/.md)
Navega por mais de 100 módulos funcionais e combina-os como blocos de construção
:::
:::li [Pesquisa de pacotes do x-cmd](/pt-pt/pkg/.md)
Descobre mais de 500 ferramentas binárias com a segurança verificada
:::
:::li [Pesquisa de comandos de instalação](/pt-pt/install/.md)
Coleção de métodos de instalação para gestores de pacotes do sistema e ferramentas de terceiros
:::
::::

## Perguntas frequentes

:::details Conflito com o Carapace {open}

**Conflito**: o autocompletar do comando `x` integrado no Carapace sobrepõe o autocompletar do próprio x-cmd.

**Solução**: em `~/.zshrc`, `~/.bashrc` ou `elvish.rc`, garante que o x-cmd seja carregado depois do carapace.

Mais informações: `x advise addon -h` e `x advise autoload -h`
:::

:::details Conflito com o plugin do Zinit {open}

**Conflito**: o Zinit inclui um plugin chamado `x` para extração de ficheiros, que conflita com o x-cmd.

**Solução**:
1. Desativa o plugin `x` do Zinit
2. Renomeia o plugin `x` do Zinit
3. Em `~/.zshrc`, garante que o x-cmd seja carregado depois do `zinit`

**Planos futuros**: estamos a estudar permitir que os utilizadores personalizem os aliases do x-cmd, mas isso exige um esforço grande e vai levar tempo.
:::

:::details Conflito com o comando `X` do X.org/Xquartz {open}

**Conflito**: no macOS e em outros sistemas de ficheiros que não distinguem maiúsculas de minúsculas, o comando `X` do `X.org/Xquartz` pode ser chamado com `x` minúsculo e acabar a conflitar com o x-cmd.

**Impacto**: normalmente mínimo. O executável do x-cmd chama-se `x-cmd`; sem o ambiente do x-cmd carregado, chamar `X` aponta para o `X.org`. Só quando os scripts usam explicitamente `x` minúsculo e o ambiente do x-cmd está carregado é que o x-cmd pode acabar por ser chamado por engano.

**Solução**: usa o comando mais explícito `Xquartz` nos scripts. (`X` é na verdade um symlink para `Xquartz`.)
:::
