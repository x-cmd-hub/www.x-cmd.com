---
url: /pt-pt/start/startup-analysis.md
---

# Análise do arranque

## Processo de carregamento

O x-cmd é instalado no diretório `$HOME/.x-cmd.root/`.

::::ol
:::li Carregamento do ficheiro de configuração do shell
O bash interativo carrega `$HOME/.bash_profile` ou `$HOME/.bashrc`, que contém:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # boot up x-cmd.
```
:::

:::li Ficheiro X de arranca
O `$HOME/.x-cmd.root/X` define a versão e localiza o diretório de código:
- Define a versão por defeito `___X_CMD_VERSION_DEFAULT=latest`
- Define `___X_CMD_ROOT` a apontar para o diretório de instalação específico, com base na versão
:::

:::li Estrutura de diretórios por versão
- latest, alpha, beta, v1 etc. apontam para diretórios de versão hexadecimais com 8 dígitos
- O ficheiro X no diretório de origem carrega o módulo xrc
- O código central gera o número de versão hexadecimal para descrever a versão com precisão
:::
::::

## Módulo xrc

O módulo xrc cuida do carregamento efetivo dos recursos:

::::ul
:::li Carregamento da base
Carrega as funções e o código necessários
:::

:::li Carregamento da configuração
Carrega os ficheiros de configuração do utilizador
:::

:::li Inicialização do ambiente interativo
- Carrega os recursos de completion de comandos
- Configura os aliases
- Carrega e configura o módulo de temas
:::
::::
