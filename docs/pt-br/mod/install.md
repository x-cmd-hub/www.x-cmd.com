---
url: /pt-br/mod/install.md
---
# x install

Instalador multiplataforma — pesquisar e instalar software e habilidades, com seleção interativa, melhor correspondência automática para CI/CD ou saída estruturada para agentes de IA


::: tip x i é a forma curta de x install — idêntico sob todos os aspectos.
x i bun é o mesmo que x install bun.
:::

::: tip Caminho de exploração recomendado:
1. x install --ls — listar todo o software registrado (suporta saída --tsv)
2. x install — sem argumentos abre a interface interativa do fzf para navegar por todo o software e as habilidades
3. x install &lt;nome&gt; — lista todos os métodos de instalação do software; selecione interativamente
4. x install &lt;prefixo&gt;/&lt;nome&gt; — pula a seleção usando o prefixo (ex.: brew/jq, best/bun)
:::

::: tip Formato do prefixo: gerenciador_de_pacotes/software
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — gerenciador de pacotes do sistema

best/jq — selecionar automaticamente o melhor método

skill/anthropics/pptx — habilidade geral

clawhub/skill-vetter — habilidade da plataforma clawhub.ai
:::

::: tip Instalação não interativa (CI, scripts) com --best, --sys, --withtool:
x install --best bun — selecionar automaticamente por prioridade

x install --sys bun — usar o gerenciador de pacotes do sistema

x install --withtool brew bun — usar o gerenciador de pacotes indicado

x install --best --priority brew,apt bun — prioridade personalizada

Os três aceitam instalação em lote e --printcmd (imprimir sem executar):

x install --best --printcmd bun vim
:::

::: tip Instale habilidades com o prefixo skill/ ou clawhub/:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

Por padrão, as habilidades vão para o ambiente global. Para controle de versão ou isolamento de projeto, use x skill: https://x-cmd.com/mod/skill
:::

::: tip Fluxo de trabalho para agentes de IA (Claude Code, OpenClaw, etc.):
1. x install --search &lt;palavra-chave&gt; — pesquisa agregada em apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;software&gt; — ver detalhes e todos os métodos de instalação
3. x install --best --printcmd &lt;software&gt; — pré-visualizar o comando de instalação e depois executá-lo

A saída oferece suporte a --json, --tsv, --csv.
:::

::: tip Sondagem do ambiente para agentes de IA (Claude Code, OpenClaw, etc.):
x install --env — obter informações de plataforma, arquitetura e distribuição

x install --available-tool — listar todos os gerenciadores de pacote suportados

x install --available-tool --installed — mostrar apenas os gerenciadores instalados

Ambos aceitam saída --json, --tsv, --csv.
:::


## Exemplo

Abrir a interface interativa para pesquisar, navegar e instalar software e habilidades

```sh
x install
```

Selecionar e instalar bun e vim interativamente

```sh
x install bun vim
```

Instalar habilidades no formato skill/* ou clawhub/*

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

Selecionar automaticamente o melhor método para instalar o bun

```sh
x install --best bun
```

Instalar o bun dando prioridade ao brew, com xpkg como alternativa

```sh
x install --best --priority brew,xpkg bun
```

Instalar vim e bun usando o brew

```sh
x install --withtool brew vim bun
```

Pré-visualizar o melhor comando de instalação do bun sem executá-lo

```sh
x install --best --printcmd bun
```

Pré-visualizar o comando de instalação do bun via brew sem executá-lo

```sh
x install --withtool brew --printcmd bun
```

Imprimir informações detalhadas e todos os métodos de instalação do bun

```sh
x install --printinfo bun
```

Emitir as informações do bun no formato JSON para agentes de IA

```sh
x install --printinfo --json bun
```

Exibir o cartão de projeto mais recente do jq (popularidade, atividade recente, scorecard)

```sh
x install --report jq
```

Mostrar juntos os métodos de instalação e o cartão do projeto do jq

```sh
x install --info jq
```

Pesquisar software e habilidades em várias fontes

```sh
x install --search ppt
```

Imprimir informações do ambiente do sistema atual

```sh
x install --env
```

Listar todo o software registrado no módulo install

```sh
x install --ls
```

Listar todos os gerenciadores de pacotes suportados no ambiente atual

```sh
x install --available-tool
```

Atualizar os arquivos de recursos do x install

```sh
x install --update
```
## Introdução



O install é um módulo usado para ajudar os usuários a instalarem rapidamente vários softwares. Ele ajuda a encontrar rápido o comando de instalação de software adequado para o sistema atual e a rodar esse comando para instalar o software.

Este módulo foi projetado para simplificar o processo de consulta dos comandos de instalação de software, de modo que você não precise procurar comandos de instalação em páginas web complicadas, e reduza a necessidade de ficar alternando entre o navegador e o ambiente de desenvolvimento, para que você possa se concentrar mais no desenvolvimento.



## Principais recursos


1. **Simples e claro**: dá direto o comando de instalação e a origem do software, sem acrescentar outras informações redundantes.
2. **Rápido**: o comando de instalação é obtido a partir do pacote de recursos de instalação agendado, e não pela rede. Portanto, você não fica limitado pela velocidade da rede.
3. **Abrangente**: para o software indicado, são oferecidos o máximo possível de métodos de instalação, para atender a diferentes cenários de uso. Ao mesmo tempo, o pacote de recursos de instalação também é mantido e atualizado regularmente.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x install --ls](/pt-br/mod/install/--ls.md) | Listar todo o software suportado pelo módulo install |
| [x install --report](/pt-br/mod/install/--report.md) | Exibir o instantâneo mais recente do cartão do projeto (popularidade, atividade recente, scorecard) de um software |
| [x install --info](/pt-br/mod/install/--info.md) | Imprimir juntos a receita de instalação e o cartão do projeto de um software |
| [x install --fzf](/pt-br/mod/install/--fzf.md) | Ativar a interface interativa do fzf para o módulo install |
| [x install --printinfo](/pt-br/mod/install/--printinfo.md) | Imprimir informações detalhadas e todos os métodos de instalação de um software (sem executar) |
| [x install --printcmd](/pt-br/mod/install/--printcmd.md) | Imprimir apenas os comandos de instalação de um software (sem executar) |
| [x install --available-tool](/pt-br/mod/install/--available-tool.md) | Consultar os gerenciadores de pacotes disponíveis no ambiente atual |
| [x install --run](/pt-br/mod/install/--run.md) | Executar o comando de instalação para instalar o software (seleção interativa por padrão) |
| [x install --best](/pt-br/mod/install/--best.md) | Selecionar automaticamente o melhor método de instalação com base na prioridade |
| [x install --sys](/pt-br/mod/install/--sys.md) | Instalar usando o gerenciador de pacotes do sistema (brew, apt, dnf, apk, etc.) |
| [x install --withtool](/pt-br/mod/install/--withtool.md) | Instalar usando um gerenciador de pacotes especificado |
| [x install --search](/pt-br/mod/install/--search.md) | [EXPERIMENTAL] Pesquisar software e habilidades em várias fontes de pacotes e plataformas de habilidades |
| [x install --env](/pt-br/mod/install/--env.md) | Imprimir informações do ambiente do sistema atual |
| [x install --update](/pt-br/mod/install/--update.md) | Atualizar as informações do índice |
