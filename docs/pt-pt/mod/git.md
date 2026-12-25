---
url: /pt-pt/mod/git.md
---
# x git

Módulo melhorado para o sistema de controlo de versões distribuído Git.

Fornece funcionalidades melhoradas de gestão de branches, gestão de configuração,

gestão de repositórios parciais, operações de sincronização e integração com

as plataformas GitHub/GitLab.



**Principais funcionalidades:**
- Clonagem rápida: tem suporte aos atalhos :gh/:gt/:gl e ao preenchimento automático do proprietário
- Melhorias de branches: criar, copiar e eliminar branches rapidamente
- Repositório parcial: gestão de sparse-checkout para repositórios grandes
- Operações em lote: executar push/pull/track em vários repositórios
- Providers de serviço: configuração de proxy otimizada para a rede chinesa


::: tip **Atalhos de clonagem:**
- `x git clone :gh/user/repo` → Clona um repositório do GitHub
- `x git clone :gt/user/repo` → Clona um repositório do Gitee
- `x git clone repo` → Clona usando o proprietário predefinido



**cl vs clone:**
- `cl`: clonagem leve, ignora ficheiros grandes do LFS, boa para navegação rápida
- `clone`: clonagem completa com todas as opções, aplica o gitconfig após clonar



**Atalhos comuns:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = comando de commit melhorado
- `x git pp` = `git pull && git push`
:::


## Exemplos

Exemplo: clonar um repositório do GitHub (usando o atalho :gh)

```sh
x git clone :gh/x-cmd/x-cmd
```

Exemplo: clonar um repositório do Gitee (usando o atalho :gt)

```sh
x git clone :gt/x-cmd/x-cmd
```

Exemplo: clonagem leve, ignora os ficheiros grandes do LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

Exemplo: mostrar o estado da árvore de trabalho

```sh
x git status
```

Exemplo: adicionar todos os ficheiros e fazer commit

```sh
x git a && x git ac 'fix: bug'
```

Exemplo: listar todos os branches

```sh
x git branch ls
```

Exemplo: clonagem esparsa, descarrega apenas o diretório de nível superior

```sh
x git part clone :gh/x-cmd/x-cmd
```

Exemplo: configurar um proxy para otimizar a rede chinesa

```sh
x git sp setup localhost:9999
```
## Introdução



O módulo git é construído sobre o comando git, para oferecer funcionalidades extras para melhorar a experiência de usar o git na linha de comandos.


- **Compatibilidade**: o módulo git herda o uso do comando git para garantir compatibilidade com o sistema de comandos git nativo.
- **Praticidade**: oferece comandos encapsulados adicionais pensados para simplificar e facilitar a leitura, junto com o recurso de completion automático do terminal interativo, permitindo que o utilizador execute operações complexas comuns e obtenha informações com facilidade.

## Utilização

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o comando `git` e as suas opções |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | executar como se o git tivesse sido iniciado no caminho indicado |
| `-c` &lt;name=value&gt; |  | passar parâmetros de configuração para o comando |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--paginate`, `-p` | enviar a saída para um paginador |
| `--no-pager`, `-P` | não enviar a saída para um paginador |
| `--no-replace-objects` | não usar refs de substituição para substituir objetos do git |
| `--bare` | usar $PWD como repositório |
| `--version` | mostrar as informações de versão |
| `--man-path` | mostrar o manpath das páginas de manual desta versão do Git e sair |
| `--info-path` | mostrar o caminho onde os ficheiros info estão instalados e sair |
| `--help`, `-h` | mostrar a mensagem de ajuda |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x git sp](/pt-pt/mod/git/sp.md) | Principalmente para otimizar o acesso ao Bitbucket, Codeberg, GitHub e GitLab na China, incluindo nomes curtos e configuração de proxies |
| [x git b](/pt-pt/mod/git/b.md) | Gestor de branches melhorado |
| [x git cfg](/pt-pt/mod/git/cfg.md) | gestor de configuração do git |
| [x git part](/pt-pt/mod/git/part.md) | gestão de repositórios parciais |
| [x git si](/pt-pt/mod/git/si.md) | fazer commit e enviar |
| [x git ci](/pt-pt/mod/git/ci.md) | registar as alterações no repositório com mensagem de commit gerada por IA opcional |
| [x git co](/pt-pt/mod/git/co.md) | Mudar de branch ou restaurar ficheiros da árvore de trabalho |
| [x git cl](/pt-pt/mod/git/cl.md) | Clonagem leve, ignora os ficheiros grandes do LFS (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/pt-pt/mod/git/clone.md) | Clonagem completa com todas as opções, aplica o gitconfig após clonar |
| [x git a](/pt-pt/mod/git/a.md) | atalho para `git add`. Adiciona o conteúdo dos ficheiros ao índice |
| [x git ac](/pt-pt/mod/git/ac.md) | atalho para `git add . && git commit -m` |
| [x git ss](/pt-pt/mod/git/ss.md) | atalho para `git status -s`. Mostra o estado da árvore de trabalho em formato curto |
| [x git s](/pt-pt/mod/git/s.md) | mostrar o estado da árvore de trabalho (subcomando predefinido) |
| [x git sm](/pt-pt/mod/git/sm.md) | atalho para `git submodule`. Inicializa, atualiza ou inspeciona submódulos |
| [x git st](/pt-pt/mod/git/st.md) | atalho para `git subtree`. Gestor de referências de subárvore |
| [x git pullr](/pt-pt/mod/git/pullr.md) | atualizar o repositório local para o manter sincronizado com o remoto |
| [x git pushr](/pt-pt/mod/git/pushr.md) | enviar as alterações do repositório local para o repositório remoto especificado |
| [x git sy](/pt-pt/mod/git/sy.md) | ação de sincronização do git |
| [x git last](/pt-pt/mod/git/last.md) | mostrar as informações de log mais recentes |
| [x git unadd](/pt-pt/mod/git/unadd.md) | repor o HEAD atual para o estado especificado |
| [x git is](/pt-pt/mod/git/is.md) | avaliar o estado do git |
| [x git meta](/pt-pt/mod/git/meta.md) | obtentor de metainformações do git |
| [x git rootout](/pt-pt/mod/git/rootout.md) | eliminar o ficheiro especificado e todo o seu histórico git |
| [x git track](/pt-pt/mod/git/track.md) | rastrear e ligar um branch remoto |
| [x git update](/pt-pt/mod/git/update.md) | obter ou clonar o repositório remoto |
| [x git backup](/pt-pt/mod/git/backup.md) | fazer uma cópia de segurança do repositório atual para outro |
| [x git all](/pt-pt/mod/git/all.md) | operações em lote do git |
| [x git pupu](/pt-pt/mod/git/pupu.md) | git pull e git push |
| [x git push](/pt-pt/mod/git/push.md) | enviar o branch |
| [x git pull](/pt-pt/mod/git/pull.md) | obter o branch atual |
| [x git c](/pt-pt/mod/git/c.md) | gestão de colaboradores no repositório atual |
| [x git i](/pt-pt/mod/git/i.md) | gestão de issues no repositório atual |
| [x git pr](/pt-pt/mod/git/pr.md) | gestão de PRs no repositório atual |
| [x git info](/pt-pt/mod/git/info.md) | mostrar as informações do repositório atual |
| [x git lz](/pt-pt/mod/git/lz.md) | usar a GUI do lazygit para fazer commit, merge, enviar, ver ou mudar de branch |
