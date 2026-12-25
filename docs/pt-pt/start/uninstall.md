---
url: /pt-pt/start/uninstall.md
---

# Desinstalar o x-cmd

Como o x-cmd ainda está em desenvolvimento inicial, alguns recursos podem não estar completamente prontos. Pedimos desculpa por qualquer transtorno causado. Para facilitar que os utilizadores reponham o ambiente do sistema, o método de desinstalação fica em posição de destaque.

## Princípios da desinstalação

O x-cmd procura ser limpo e portátil, por isso o processo de desinstalação é bem simples. As modificações do x-cmd nos ficheiros do diretório de utilizador limitam-se aos dois pontos a seguir:

1. O x-cmd descarrega todo o código e os ficheiros de runtime para o diretório `$HOME/.x-cmd.root`
2. Para carregar o x-cmd automaticamente ao iniciar o bash e o zsh, é adicionado código de carregamento aos ficheiros `.bashrc` e `.zshrc`: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Métodos de desinstalação

::::ol
:::li Desinstalação manual

Com base nos princípios acima, os passos de desinstalação são:

1. **Remove o código de carregamento:** nos ficheiros `.bashrc` e `.zshrc` (ou no ficheiro de inicialização do shell correspondente), encontra as linhas que contêm `.x-cmd` e apaga-as
2. **(Opcional) Apaga a pasta do x-cmd:** se quiseres remover por completo o código, os dados e os pacotes do x-cmd, apaga o diretório `$HOME/.x-cmd.root`
:::
:::li Desinstalar usando um comando

1. **Limpa o carregamento automático:** executa o comando `x boot clear` para remover dos ficheiros de inicialização o código que carrega o x-cmd automaticamente
2. **(Opcional) Apaga a pasta do x-cmd:** apaga manualmente o diretório `$HOME/.x-cmd.root`: `rm -rf ~/.x-cmd.root`
:::
::::

## Observações

:::warning Apagar o `$HOME/.x-cmd.root` pode fazer com que as instâncias do x-cmd em execução se comportem mal
Apagar este diretório pode fazer com que as instâncias do x-cmd em execução se comportem mal, porque elas dependem do código, da configuração ou dos ficheiros temporários que ficam nele.

Recomendações:
1. **Fecha todos os processos de shell relacionados com o x-cmd antes de apagar**
2. **Prioriza a remoção do código de carregamento:** se não quiseres apagar imediatamente o diretório `$HOME/.x-cmd.root` (por exemplo, por preocupação com o uso de espaço em disco), é recomendável apagar apenas o código de carregamento. Espera até confirmares que todos os processos de shell relacionados foram fechados (por exemplo, depois de reiniciar o sistema) antes de apagar o diretório

O diretório `$HOME/.x-cmd.root` costuma conter apenas código descompactado e ficheiros de configuração, ocupando pouco espaço; mas ele também contém ficheiros binários e caches, que podem ocupar mais espaço em disco.
:::

## Perguntas frequentes

:::details Por que não fornecemos um mecanismo de deteção de processos do x-cmd? {open}
Hoje, qualquer esquema para detetar se o x-cmd está a correr noutros shells traz alguns efeitos colaterais inaceitáveis:

1. **Exige um processo em segundo plano residente na memória**
2. **Exige a escrita de ficheiros, o que pode deixar resíduos** — se o shell sai de forma anormal, a função de limpeza pode não ser executada, deixando ficheiros residuais
3. **Aumenta o tempo de arranque**

Uma solução com processo em segundo plano pode ser considerada depois da v6.0.0, com uma explicação detalhada fornecida na ocasião.
:::
