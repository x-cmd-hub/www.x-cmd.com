---
url: /pt-br/start/design-consistency.md
---

# Filosofia do x-cmd -- Consistência na medida do possível

A complexidade das linhas de comando vem de 40 anos de conflitos acumulados de nomenclatura e interação. Imagine se cada aplicativo de um sistema operacional tivesse um jeito diferente de fechar. O x-cmd tenta aliviar esse problema, oferecendo aos usuários uma curva suave de migração e exploração.

## Conceitos e comportamentos introduzidos e amplamente usados no x-cmd

::::ul
:::li Terminologia use/try
Nos módulos do x-cmd, os termos `use` e `try` são reutilizados de propósito:

- `use`: tem efeito global
- `try`: só tem efeito na sessão de shell atual

Exemplo:
```bash
# usa o jq diretamente em todas as sessões de shell do x-cmd
x env use jq

# usa o jq só na sessão atual, sem afetar as outras sessões
x env try jq
```
:::

:::li Cenários de aplicação
Além dos módulos env/pkg, os módulos a seguir também usam esses conceitos:

| Categoria | Módulo |
|----------|--------|
| Gerenciamento de temas | [`x theme`](/pt-br/mod/theme.md), [`x starship`](/pt-br/mod/starship.md), [`x ohmyposh`](/pt-br/mod/ohmyposh.md) |
| Gerenciamento de pacotes | [`x pixi`](/pt-br/mod/pixi.md) ([`x pixi use <pkg>`](/pt-br/mod/pixi.md)), [`x asdf`](/pt-br/mod/asdf.md) ([`x asdf use <pkg>`](/pt-br/mod/asdf.md)), [`x cosmo`](/pt-br/mod/cosmo.md) ([`x cosmo use <pkg>`](/pt-br/mod/cosmo.md)) |
:::

:::li Por que não install/setup?
Evitamos de propósito termos como `install`, `setup` ou até `global`. Esses termos são amplamente usados, mas interpretados de formas diferentes por comandos diferentes, o que gera desvios relevantes.

O x-cmd tenta (embora seja difícil) evitar o conceito de "instalação" na documentação técnica, expandindo-o em comportamentos concretos (como baixar, aplicar, carregar caminhos de binários no PATH) para ilustrar com clareza a diferença — como o x-cmd evita com cuidado ou reduz o impacto do software no ambiente e no sistema, em comparação com os comportamentos tradicionais.
:::

:::li `-h` e `--help`
O comportamento dos parâmetros `-h` e `--help` só foi definido por completo nos últimos dois anos:

1. São subcomandos, embora pareçam parâmetros (começam com `-`)
2. Retornam 0, e não 1, 64 ou outros códigos
3. Saída destacada em TTY; texto simples nos demais casos
4. Formatos JSON e YAML serão oferecidos sob demanda no futuro

Esse subcomando devolve a documentação de ajuda padrão, normalmente com exemplos do tldr e descrições dos parâmetros. Cada descrição de parâmetro costuma ocupar uma linha; se aparecer uma segunda linha, é informação complementar, e a segunda linha e as seguintes são exibidas em cinza.
:::
::::

:::details Público-alvo da documentação de ajuda {open}
A documentação de ajuda não dá explicações demais para pessoas usuárias e iniciantes:

1. Para quem já conhece o basics, tem modelos mentais prontos e consegue transferir o conhecimento existente enquanto explora novos usos
2. Para LLMs. O LLM Agent do x-cmd coleta essa informação para entender com precisão o uso dos comandos, preparar o conteúdo de que os usuários precisam e, no fim, gerar comandos corretos
:::

## Comportamento na interrupção SIGINT

::::ul
:::li Retorna 130 na interrupção
Quando o usuário aperta Ctrl+C ou um processo é interrompido por SIGINT, o código de saída da função é uniformemente 130.
:::

:::li Interceptação da interrupção e proteção de cenário
Se um programa intercepta o código de saída 130 (por exemplo, para operações de rollback), o x-cmd garante que esses comportamentos de interceptação estejam disponíveis. Nesse aspecto, o comportamento padrão do modo interativo do Zsh foi modificado para ficar consistente com os outros POSIX Shells.
:::
::::

## Erros de parâmetro

1. Retorna 64 quando o formato do parâmetro está incorreto
2. Alguns parâmetros estão incorretos dado o estado atual, normalmente classificados como 1 ou outros valores de retorno; mas em alguns casos, assumindo que o usuário passou parâmetros inválidos ciente do estado atual, é retornado 64

## Subcomando de configuração de módulo `--cfg`

Um comportamento unificado recente: nos módulos configuráveis, a aplicação de configurações é aberta uniformemente pelo subcomando `--cfg`.

Antes também eram fornecidos os subcomandos `--init` e `init`, mas o termo `init` é muito comum e pode conflitar com alguns subcomandos de comandos nativos.

`cfg` é um termo escolhido com cuidado, normalmente uma abreviação de `config` (comumente abreviado como `conf`), mais o prefixo `--`, o que reduz possíveis conflitos.

## Comportamento em TTY e fora do TTY

1. Em ambientes TTY, tenta abrir aplicações gráficas ou oferecer saída colorida

## Subcomando fz

Gostamos muito de usar fzf para escrever aplicações densas em informação para os módulos. No entanto, o x-cmd primeiro considera ambientes especialmente restritivos (ambientes em que o fzf não pode ser usado).

Por isso, as TUIs escritas em awk continuam sendo mantidas e desenvolvidas nos módulos correspondentes, mesmo quando definidas como aplicações padrão. Os usuários que quiserem abrir as aplicações escritas com fzf podem usar uniformemente o subcomando `fz`:

```bash
x ccal fz  # x ccal
```

## Subcomando ls

Seguindo o princípio de que `ls` é a abreviatura de `list`, a maioria dos módulos oferece um subcomando como `ls` para consultar informações.

Em geral, os dados processados por `ls` são apresentados em forma de tabela; uma aplicação TUI de tabela é aberta, o que permite ao usuário ver e operar com facilidade.

Em cenários fora do TTY, a saída de `ls` será TSV, uma estrutura de dados muito conveniente para processamento com awk. Além disso, os formatos `--json` ou `--yml` costumam ser oferecidos.

## Par setup / tdown

Para a semântica pareada de "estabelecer um ambiente" e "desfazê-lo depois", o x-cmd usa uniformemente o par `setup` / `tdown`:

- `setup`: prepara o ambiente (escrever a configuração, adicionar ao PATH, inicializar o estado etc.)
- `tdown`: abreviatura de `teardown` — acreditamos que a pronúncia e a correspondência de letras de `tdown` combinam com `teardown` da forma mais natural, por isso virou uma convenção

Por que não ficar com o mais comum `install` / `uninstall` ou `setup` / `cleanup`:

- `install` / `uninstall` carregam uma forte bagagem de "instalação em nível de sistema", o que não corresponde ao comportamento real do x-cmd, de "busca sob demanda, uso na sessão atual"
- `tdown` mapeia direto para `teardown`, evitando o desconforto que prefixos de negação no estilo `un-` podem trazer
- `tdown` lê de forma natural — `t` de "tear", `down` de "down" — o mais perto possível da palavra original

Exemplo:

```bash
x agent setup
x agent tdown
```
