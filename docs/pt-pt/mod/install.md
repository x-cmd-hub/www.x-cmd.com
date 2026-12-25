---
url: /pt-pt/mod/install.md
---
# x install

Instalador multiplataforma — pesquisar e instalar software e competências, com seleção interativa, melhor correspondência automática para CI/CD ou saída estruturada para agentes de IA


::: tip x i é a forma curta de x install — idêntico em todos os aspetos.
x i bun é o mesmo que x install bun.
:::

::: tip Percurso de exploração recomendado:
1. x install --ls — listar todo o software registado (suporta saída --tsv)
2. x install — sem argumentos abre a interface interativa do fzf para navegar por todo o software e pelas competências
3. x install &lt;nome&gt; — lista todos os métodos de instalação do software; seleciona interativamente
4. x install &lt;prefixo&gt;/&lt;nome&gt; — salta a seleção usando o prefixo (ex.: brew/jq, best/bun)
:::

::: tip Formato do prefixo: gestor_de_pacotes/software
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — gestor de pacotes do sistema

best/jq — selecionar automaticamente o melhor método

skill/anthropics/pptx — competência geral

clawhub/skill-vetter — competência da plataforma clawhub.ai
:::

::: tip Instalação não interativa (CI, scripts) com --best, --sys, --withtool:
x install --best bun — selecionar automaticamente por prioridade

x install --sys bun — usar o gestor de pacotes do sistema

x install --withtool brew bun — usar o gestor de pacotes indicado

x install --best --priority brew,apt bun — prioridade personalizada

Os três aceitam instalação em lote e --printcmd (imprimir sem executar):

x install --best --printcmd bun vim
:::

::: tip Instala competências com o prefixo skill/ ou clawhub/:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

Por predefinição, as competências vão para o ambiente global. Para controlo de versões ou isolamento de projeto, usa x skill: https://x-cmd.com/mod/skill
:::

::: tip Fluxo de trabalho para agentes de IA (Claude Code, OpenClaw, etc.):
1. x install --search &lt;palavra-chave&gt; — pesquisa agregada em apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;software&gt; — ver detalhes e todos os métodos de instalação
3. x install --best --printcmd &lt;software&gt; — pré-visualizar o comando de instalação e depois executá-lo

A saída tem suporte a --json, --tsv, --csv.
:::

::: tip Sondagem do ambiente para agentes de IA (Claude Code, OpenClaw, etc.):
x install --env — obter informações de plataforma, arquitetura e distribuição

x install --available-tool — listar todos os gestores de pacotes suportados

x install --available-tool --installed — mostrar apenas os gestores instalados

Ambos aceitam saída --json, --tsv, --csv.
:::


## Exemplos

Abrir a interface interativa para pesquisar, navegar e instalar software e competências

```sh
x install
```

Selecionar e instalar bun e vim interativamente

```sh
x install bun vim
```

Instalar competências no formato skill/* ou clawhub/*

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

Pré-visualizar o melhor comando de instalação do bun sem o executar

```sh
x install --best --printcmd bun
```

Pré-visualizar o comando de instalação do bun via brew sem o executar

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

Mostrar o cartão de projeto mais recente do jq (popularidade, atividade recente, scorecard)

```sh
x install --report jq
```

Mostrar em conjunto os métodos de instalação e o cartão do projeto do jq

```sh
x install --info jq
```

Pesquisar software e competências em várias fontes

```sh
x install --search ppt
```

Imprimir informações do ambiente do sistema atual

```sh
x install --env
```

Listar todo o software registado no módulo install

```sh
x install --ls
```

Listar todos os gestores de pacotes suportados no ambiente atual

```sh
x install --available-tool
```

Atualizar os ficheiros de recursos do x install

```sh
x install --update
```
## Introdução



O install é um módulo usado para ajudar os utilizadores a instalarem rapidamente vários softwares. Ele ajuda a encontrar rápido o comando de instalação de software adequado para o sistema atual e a executar esse comando para instalar o software.

Este módulo foi projetado para simplificar o processo de consulta dos comandos de instalação de software, de modo que tu não precises procurar comandos de instalação em páginas web complicadas, e reduz a necessidade de ficar a alternar entre o navegador e o ambiente de desenvolvimento, para que tu possas se concentrar mais no desenvolvimento.



## Principais recursos


1. **Simples e claro**: dá direto o comando de instalação e a origem do software, sem acrescentar outras informações redundantes.
2. **Rápido**: o comando de instalação é obtido a partir do pacote de recursos de instalação agendado, e não pela rede. Portanto, tu não ficas limitado pela velocidade da rede.
3. **Abrangente**: para o software indicado, são oferecidos o máximo possível de métodos de instalação, para atender a diferentes cenários de uso. Ao mesmo tempo, o pacote de recursos de instalação também é mantido e atualizado regularmente.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x install --ls](/pt-pt/mod/install/--ls.md) | Listar todo o software suportado pelo módulo install |
| [x install --report](/pt-pt/mod/install/--report.md) | Mostrar o instantâneo mais recente do cartão do projeto (popularidade, atividade recente, scorecard) de um software |
| [x install --info](/pt-pt/mod/install/--info.md) | Imprimir em conjunto a receita de instalação e o cartão do projeto de um software |
| [x install --fzf](/pt-pt/mod/install/--fzf.md) | Ativar a interface interativa do fzf para o módulo install |
| [x install --printinfo](/pt-pt/mod/install/--printinfo.md) | Imprimir informações detalhadas e todos os métodos de instalação de um software (sem executar) |
| [x install --printcmd](/pt-pt/mod/install/--printcmd.md) | Imprimir apenas os comandos de instalação de um software (sem executar) |
| [x install --available-tool](/pt-pt/mod/install/--available-tool.md) | Consultar os gestores de pacotes disponíveis no ambiente atual |
| [x install --run](/pt-pt/mod/install/--run.md) | Executar o comando de instalação para instalar o software (seleção interativa por predefinição) |
| [x install --best](/pt-pt/mod/install/--best.md) | Selecionar automaticamente o melhor método de instalação com base na prioridade |
| [x install --sys](/pt-pt/mod/install/--sys.md) | Instalar usando o gestor de pacotes do sistema (brew, apt, dnf, apk, etc.) |
| [x install --withtool](/pt-pt/mod/install/--withtool.md) | Instalar usando um gestor de pacotes especificado |
| [x install --search](/pt-pt/mod/install/--search.md) | [EXPERIMENTAL] Pesquisar software e competências em várias fontes de pacotes e plataformas de competências |
| [x install --env](/pt-pt/mod/install/--env.md) | Imprimir informações do ambiente do sistema atual |
| [x install --update](/pt-pt/mod/install/--update.md) | Atualizar as informações do índice |
