---
url: /pt-br/mod/git.md
---
# x git

Módulo aprimorado para o sistema de controle de versão distribuído Git.

Fornece funcionalidades aprimoradas de gerenciamento de branches, gerenciamento de configuração,

gerenciamento de repositórios parciais, operações de sincronização e integração com

as plataformas GitHub/GitLab.



**Principais recursos:**
- Clonagem rápida: suporta os atalhos :gh/:gt/:gl e autocompletar do proprietário
- Aprimoramento de branches: criar, copiar e excluir branches rapidamente
- Repositório parcial: gerenciamento de sparse-checkout para repositórios grandes
- Operações em lote: executar push/pull/track em vários repositórios
- Provedores de serviço: configuração de proxy otimizada para a rede chinesa


::: tip **Atalhos de clonagem:**
- `x git clone :gh/user/repo` → Clona um repositório do GitHub
- `x git clone :gt/user/repo` → Clona um repositório do Gitee
- `x git clone repo` → Clona usando o proprietário padrão



**cl vs clone:**
- `cl`: clonagem leve, ignora arquivos grandes do LFS, bom para navegação rápida
- `clone`: clonagem completa com todas as opções, aplica o gitconfig após clonar



**Atalhos comuns:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = comando de commit aprimorado
- `x git pp` = `git pull && git push`
:::


## Exemplo

Exemplo: clonar um repositório do GitHub (usando o atalho :gh)

```sh
x git clone :gh/x-cmd/x-cmd
```

Exemplo: clonar um repositório do Gitee (usando o atalho :gt)

```sh
x git clone :gt/x-cmd/x-cmd
```

Exemplo: clonagem leve, ignora os arquivos grandes do LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

Exemplo: exibir o status da árvore de trabalho

```sh
x git status
```

Exemplo: adicionar todos os arquivos e fazer commit

```sh
x git a && x git ac 'fix: bug'
```

Exemplo: listar todos os branches

```sh
x git branch ls
```

Exemplo: clonagem esparsa, baixa apenas o diretório de nível superior

```sh
x git part clone :gh/x-cmd/x-cmd
```

Exemplo: configurar um proxy para otimizar a rede chinesa

```sh
x git sp setup localhost:9999
```
## Introdução



O módulo git é construído sobre o comando git, com o objetivo de oferecer funcionalidades extras para melhorar a experiência de usar o git na linha de comando.


- **Compatibilidade**: o módulo git herda o uso do comando git para garantir compatibilidade com o sistema de comandos git nativo.
- **Praticidade**: oferece comandos encapsulados adicionais pensados para simplificar e facilitar a leitura, junto com o recurso de completion automático do terminal interativo, permitindo que o usuário execute operações complexas comuns e obtenha informações com facilidade.

## Uso

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o comando `git` e suas opções |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | executar como se o git tivesse sido iniciado no caminho informado |
| `-c` &lt;name=value&gt; |  | passar parâmetros de configuração para o comando |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--paginate`, `-p` | enviar a saída para um paginador |
| `--no-pager`, `-P` | não enviar a saída para um paginador |
| `--no-replace-objects` | não usar refs de substituição para substituir objetos do git |
| `--bare` | usar $PWD como repositório |
| `--version` | exibir as informações de versão |
| `--man-path` | exibir o manpath das páginas de manual desta versão do Git e sair |
| `--info-path` | exibir o caminho onde os arquivos info estão instalados e sair |
| `--help`, `-h` | exibir a mensagem de ajuda |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x git sp](/pt-br/mod/git/sp.md) | Principalmente para otimizar o acesso a Bitbucket, Codeberg, GitHub e GitLab na China, incluindo nomes curtos e configuração de proxies |
| [x git b](/pt-br/mod/git/b.md) | Gerenciador de branches aprimorado |
| [x git cfg](/pt-br/mod/git/cfg.md) | gerenciador de configuração do git |
| [x git part](/pt-br/mod/git/part.md) | gerenciamento de repositórios parciais |
| [x git si](/pt-br/mod/git/si.md) | commitar e enviar |
| [x git ci](/pt-br/mod/git/ci.md) | registrar as alterações no repositório com mensagem de commit gerada por IA opcional |
| [x git co](/pt-br/mod/git/co.md) | Trocar de branch ou restaurar arquivos da árvore de trabalho |
| [x git cl](/pt-br/mod/git/cl.md) | Clonagem leve, ignora os arquivos grandes do LFS (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/pt-br/mod/git/clone.md) | Clonagem completa com todas as opções, aplica o gitconfig após clonar |
| [x git a](/pt-br/mod/git/a.md) | atalho para `git add`. Adiciona o conteúdo dos arquivos ao índice |
| [x git ac](/pt-br/mod/git/ac.md) | atalho para `git add . && git commit -m` |
| [x git ss](/pt-br/mod/git/ss.md) | atalho para `git status -s`. Exibe o status da árvore de trabalho em formato curto |
| [x git s](/pt-br/mod/git/s.md) | exibir o status da árvore de trabalho (subcomando padrão) |
| [x git sm](/pt-br/mod/git/sm.md) | atalho para `git submodule`. Inicializa, atualiza ou inspeciona submódulos |
| [x git st](/pt-br/mod/git/st.md) | atalho para `git subtree`. Gerenciador de referências de subárvore |
| [x git pullr](/pt-br/mod/git/pullr.md) | atualizar o repositório local para mantê-lo sincronizado com o remoto |
| [x git pushr](/pt-br/mod/git/pushr.md) | enviar as alterações do repositório local para o repositório remoto especificado |
| [x git sy](/pt-br/mod/git/sy.md) | ação de sincronização do git |
| [x git last](/pt-br/mod/git/last.md) | exibir as informações de log mais recentes |
| [x git unadd](/pt-br/mod/git/unadd.md) | redefinir o HEAD atual para o estado especificado |
| [x git is](/pt-br/mod/git/is.md) | avaliar o status do git |
| [x git meta](/pt-br/mod/git/meta.md) | obtificador de metainformações do git |
| [x git rootout](/pt-br/mod/git/rootout.md) | excluir o arquivo especificado e todo o seu histórico git |
| [x git track](/pt-br/mod/git/track.md) | rastrear e conectar um branch remoto |
| [x git update](/pt-br/mod/git/update.md) | buscar ou clonar o repositório remoto |
| [x git backup](/pt-br/mod/git/backup.md) | fazer backup do repositório atual para outro |
| [x git all](/pt-br/mod/git/all.md) | operações em lote do git |
| [x git pupu](/pt-br/mod/git/pupu.md) | git pull e git push |
| [x git push](/pt-br/mod/git/push.md) | enviar o branch |
| [x git pull](/pt-br/mod/git/pull.md) | obter o branch atual |
| [x git c](/pt-br/mod/git/c.md) | gerenciamento de colaboradores no repositório atual |
| [x git i](/pt-br/mod/git/i.md) | gerenciamento de issues no repositório atual |
| [x git pr](/pt-br/mod/git/pr.md) | gerenciamento de PRs no repositório atual |
| [x git info](/pt-br/mod/git/info.md) | exibir as informações do repositório atual |
| [x git lz](/pt-br/mod/git/lz.md) | usar a GUI do lazygit para commitar, mesclar, enviar, ver ou trocar de branch |
