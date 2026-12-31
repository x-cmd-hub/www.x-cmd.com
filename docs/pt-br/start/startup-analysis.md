---
url: /pt-br/start/startup-analysis.md
---

# Análise do arranque

## Processo de carregamento

O x-cmd é instalado no diretório `$HOME/.x-cmd.root/`.

::::ol
:::li Carregamento do arquivo de configuração do shell
O bash interativo carrega `$HOME/.bash_profile` ou `$HOME/.bashrc`, que contém:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # boot up x-cmd.
```
:::

:::li Arquivo de partida X
O `$HOME/.x-cmd.root/X` define a versão e localiza o diretório de código:
- Define a versão padrão `___X_CMD_VERSION_DEFAULT=latest`
- Define `___X_CMD_ROOT` apontando para o diretório de instalação específico, com base na versão
:::

:::li Estrutura de diretórios por versão
- latest, alpha, beta, v1 etc. apontam para diretórios de versão hexadecimais de 8 dígitos
- O arquivo X na pasta de origem carrega o módulo xrc
- O número de versão hexadecimal é gerado pelo código central para descrever a versão com precisão
:::
::::

## Módulo xrc

O módulo xrc cuida do carregamento efetivo dos recursos:

::::ul
:::li Carregamento da base
Carrega as funções e o código necessários
:::

:::li Carregamento da configuração
Carrega os arquivos de configuração do usuário
:::

:::li Inicialização do ambiente interativo
- Carrega os recursos de completion de comandos
- Configura os aliases
- Carrega e configura o módulo de temas
:::
::::
