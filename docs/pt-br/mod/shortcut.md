---
url: /pt-br/mod/shortcut.md
---
# x shortcut

Configuração única, efeito permanente. Suporta ash, bash, csh, dash, elvish, fish, nu, xonsh e mais.

Defina nomes curtos para substituir comandos longos, como `xd` para `x docker` ou `ll` para `ls -lah`.


::: tip
- Os atalhos são armazenados em um arquivo de configuração YAML e compilados em código específico do shell
- Use `x shortcut set --x-cmd <cmd>` para criar atalhos integrados ao x-cmd
- Use `x shortcut compile <shell>` para gerar código de alias específico do shell
- Use `x shortcut ls` para ver todos os atalhos
:::


## Exemplo

Definir xd como atalho para x docker

```sh
x shortcut set --x-cmd docker xd
```

Definir ll como atalho para ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

Listar todos os atalhos

```sh
x shortcut ls
```

Exibir a configuração em formato legível por pessoas

```sh
x shortcut get --format human <name>
```

Excluir o atalho mac

```sh
x shortcut unset mac
```

Habilitar o atalho mac

```sh
x shortcut enable mac
```

Desabilitar o atalho mac

```sh
x shortcut disable mac
```

Renomear o atalho m para mcli

```sh
x shortcut rename m mcli
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shortcut set](/pt-br/mod/shortcut/set.md) | Defina o nome do atalho e a string de comando de destino |
| [x shortcut unset](/pt-br/mod/shortcut/unset.md) | Excluir um atalho |
| [x shortcut get](/pt-br/mod/shortcut/get.md) | Obter o conteúdo da configuração de atalhos |
| [x shortcut cat](/pt-br/mod/shortcut/cat.md) | Exibir o conteúdo do arquivo de configuração de atalhos |
| [x shortcut init](/pt-br/mod/shortcut/init.md) | Inicializar os atalhos disponíveis para o ambiente atual |
| [x shortcut ls](/pt-br/mod/shortcut/ls.md) | Listar todos os atalhos |
| [x shortcut rename](/pt-br/mod/shortcut/rename.md) | Renomear um atalho |
| [x shortcut disable](/pt-br/mod/shortcut/disable.md) | Desabilitar atalhos |
| [x shortcut enable](/pt-br/mod/shortcut/enable.md) | Habilitar atalhos |
| [x shortcut compile](/pt-br/mod/shortcut/compile.md) | Compilar a configuração de atalhos em arquivos de código específicos do shell |
| [x shortcut default](/pt-br/mod/shortcut/default.md) | Redefinir para usar o arquivo de configuração de atalhos padrão |
| [x shortcut default_merge](/pt-br/mod/shortcut/default_merge.md) | Mesclar com o arquivo de configuração de atalhos padrão |
