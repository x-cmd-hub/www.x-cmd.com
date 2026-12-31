---
url: /pt-br/mod/advise.md
---
# x advise

Através do advise jso, fornece sugestões para o comando atual (conclusão, ajuda ...)


::: tip
Em um terminal interativo (zsh &gt; 5.0 ou bash), pode-se usar Tab para obter as informações de conclusão
:::

::: tip Definir a variável `___X_CMD_ADVISE_DISABLE` como 1 desativa o recurso de conclusão de comandos do advise.
A variável `___X_CMD_ADVISE_WITHOUT_DESC` definida como 1 controla não exibir as informações de descrição durante a conclusão automática

A variável `___X_CMD_LANG` controla o idioma exibido na conclusão automática (zh ou en)
:::

::: tip
Quando a variável `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` está definida como 1, configurar o x-cmd em um ambiente SHELL NÃO POSIX (elv, fish, nu, onsh, tcsh) dispara a ativação da injeção do advise.
:::


## Exemplo

Exemplo: ver a especificação do advise (início rápido de IA)

```sh
x advise spec
```

Exemplo: listar os arquivos advise jso carregados

```sh
x advise ls
```

Exemplo: ver o conteúdo advise jso do tldr

```sh
x advise cat tldr
```

Exemplo: carregar a configuração de conclusão para um comando

```sh
x advise init tldr tldr/advise.jso
```

Exemplo: atualizar todos os pacotes de conclusão

```sh
x advise man update all
```

Exemplo: usar o Carapace como ferramenta externa de conclusão

```sh
x advise addon use carapace
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x advise ls](/pt-br/mod/advise/ls.md) | Mostrar todos os arquivos advise jso disponíveis |
| [x advise rm](/pt-br/mod/advise/rm.md) | Excluir os arquivos advise jso carregados especificados; vazio exclui todos por padrão |
| [x advise which](/pt-br/mod/advise/which.md) | Retorna o caminho correspondente ao arquivo advise jso carregado |
| [x advise cat](/pt-br/mod/advise/cat.md) | Exibe o arquivo advise jso especificado. |
| [x advise init](/pt-br/mod/advise/init.md) | Carregar a conclusão de comandos usando o arquivo advise jso |
| [x advise addon](/pt-br/mod/advise/addon.md) | Escolher se usar ferramentas externas para a conclusão de comandos |
| [x advise spec](/pt-br/mod/advise/spec.md) | Exibir a documentação da especificação do advise |
| [x advise man](/pt-br/mod/advise/man.md) | Gerenciar os arquivos advise jso do x-cmd/advise e bash/zsh-completion |
| [x advise autoload](/pt-br/mod/advise/autoload.md) | Gerenciar o modo de carregamento automático da conclusão de comandos do x-cmd |
