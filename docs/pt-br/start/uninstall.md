---
url: /pt-br/start/uninstall.md
---

# Desinstalando o x-cmd

Como o x-cmd ainda está em desenvolvimento inicial, alguns recursos podem não estar completamente prontos. Pedimos desculpas por qualquer transtorno causado. Para facilitar que os usuários restaurem o ambiente do sistema, o método de desinstalação fica em posição de destaque.

## Princípios da desinstalação

O x-cmd busca ser limpo e portátil, por isso o processo de desinstalação é bem simples. As modificações do x-cmd nos arquivos do diretório de usuário se limitam aos dois pontos a seguir:

1. O x-cmd baixa todo o código e os arquivos de runtime para o diretório `$HOME/.x-cmd.root`
2. Para carregar o x-cmd automaticamente ao iniciar o bash e o zsh, é adicionado código de carregamento aos arquivos `.bashrc` e `.zshrc`: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Métodos de desinstalação

::::ol
:::li Desinstalação manual

Com base nos princípios acima, os passos de desinstalação são:

1. **Remova o código de carregamento:** nos arquivos `.bashrc` e `.zshrc` (ou no arquivo de inicialização do shell correspondente), encontre as linhas que contêm `.x-cmd` e apague-as
2. **(Opcional) Apague a pasta do x-cmd:** se quiser remover por completo o código, os dados e os pacotes do x-cmd, apague o diretório `$HOME/.x-cmd.root`
:::
:::li Desinstalar usando comando

1. **Limpe o carregamento automático:** execute o comando `x boot clear` para remover dos arquivos de inicialização o código que carrega o x-cmd automaticamente
2. **(Opcional) Apague a pasta do x-cmd:** apague manualmente o diretório `$HOME/.x-cmd.root`: `rm -rf ~/.x-cmd.root`
:::
::::

## Observações

:::warning Apagar o `$HOME/.x-cmd.root` pode fazer com que as instâncias do x-cmd em execução se comportem mal
Apagar este diretório pode fazer com que as instâncias do x-cmd em execução se comportem mal, porque elas dependem do código, da configuração ou dos arquivos temporários que ficam nele.

Recomendações:
1. **Feche todos os processos de shell relacionados ao x-cmd antes de apagar**
2. **Priorize a remoção do código de carregamento:** se você não quiser apagar imediatamente o diretório `$HOME/.x-cmd.root` (por exemplo, por preocupação com o uso de espaço em disco), é recomendável apagar apenas o código de carregamento. Espere até confirmar que todos os processos de shell relacionados foram fechados (por exemplo, depois de reiniciar o sistema) antes de apagar o diretório

O diretório `$HOME/.x-cmd.root` costuma conter apenas código descompactado e arquivos de configuração, ocupando pouco espaço; mas ele também contém arquivos binários e caches, que podem ocupar mais espaço em disco.
:::

## Perguntas frequentes

:::details Por que não fornecemos um mecanismo de detecção de processos do x-cmd? {open}
Hoje, qualquer esquema para detectar se o x-cmd está rodando em outros shells traz alguns efeitos colaterais inaceitáveis:

1. **Exige um processo em segundo plano permanecendo na memória**
2. **Exige a escrita de arquivos, o que pode deixar resíduos** — se o shell sai de forma anormal, a função de limpeza pode não ser executada, deixando arquivos residuais
3. **Aumenta o tempo de partida**

Uma solução com processo em segundo plano pode ser considerada depois da v6.0.0, com uma explicação detalhada fornecida na ocasião.
:::
