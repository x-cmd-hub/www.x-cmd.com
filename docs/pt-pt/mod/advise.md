---
url: /pt-pt/mod/advise.md
---
# x advise

Através do advise jso, fornece sugestões para o comando atual (preenchimento, ajuda ...)


::: tip
Num terminal interativo (zsh &gt; 5.0 ou bash), pode usar-se Tab para obter as informações de preenchimento automático
:::

::: tip Definir a variável `___X_CMD_ADVISE_DISABLE` como 1 desativa a funcionalidade de preenchimento automático de comandos do advise.
A variável `___X_CMD_ADVISE_WITHOUT_DESC` definida como 1 faz com que as descrições não sejam apresentadas durante o preenchimento automático

A variável `___X_CMD_LANG` controla o idioma apresentado no preenchimento automático (zh ou en)
:::

::: tip
Quando a variável `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` está definida como 1, configurar o x-cmd num ambiente SHELL NÃO POSIX (elv, fish, nu, onsh, tcsh) aciona a ativação da injeção do advise.
:::


## Exemplos

Exemplo: ver a especificação do advise (início rápido de IA)

```sh
x advise spec
```

Exemplo: listar os ficheiros advise jso carregados

```sh
x advise ls
```

Exemplo: ver o conteúdo advise jso do tldr

```sh
x advise cat tldr
```

Exemplo: carregar a configuração de preenchimento automático para um comando

```sh
x advise init tldr tldr/advise.jso
```

Exemplo: atualizar todos os pacotes de preenchimento automático

```sh
x advise man update all
```

Exemplo: usar o Carapace como ferramenta externa de preenchimento automático

```sh
x advise addon use carapace
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x advise ls](/pt-pt/mod/advise/ls.md) | Mostrar todos os ficheiros advise jso disponíveis |
| [x advise rm](/pt-pt/mod/advise/rm.md) | Eliminar os ficheiros advise jso carregados especificados; se vazio, elimina todos por defeito |
| [x advise which](/pt-pt/mod/advise/which.md) | Devolve o caminho correspondente ao ficheiro advise jso carregado |
| [x advise cat](/pt-pt/mod/advise/cat.md) | Apresenta o ficheiro advise jso especificado. |
| [x advise init](/pt-pt/mod/advise/init.md) | Carregar o preenchimento automático de comandos com o ficheiro advise jso |
| [x advise addon](/pt-pt/mod/advise/addon.md) | Escolher se se usam ferramentas externas para o preenchimento automático de comandos |
| [x advise spec](/pt-pt/mod/advise/spec.md) | Apresentar a documentação da especificação do advise |
| [x advise man](/pt-pt/mod/advise/man.md) | Gerir os ficheiros advise jso do x-cmd/advise e bash/zsh-completion |
| [x advise autoload](/pt-pt/mod/advise/autoload.md) | Gerir o modo de carregamento automático do preenchimento de comandos do x-cmd |
