---
url: /pt-pt/mod/shortcut.md
---
# x shortcut

Configuração única, efeito permanente. Compatível com ash, bash, csh, dash, elvish, fish, nu, xonsh e outros.

Define nomes curtos para substituir comandos longos, como `xd` para `x docker` ou `ll` para `ls -lah`.


::: tip
- Os atalhos são armazenados num ficheiro de configuração YAML e compilados em código específico da shell
- Usa `x shortcut set --x-cmd <cmd>` para criar atalhos integrados no x-cmd
- Usa `x shortcut compile <shell>` para gerar código de alias específico da shell
- Usa `x shortcut ls` para ver todos os atalhos
:::


## Exemplos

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

Apresentar a configuração em formato legível por pessoas

```sh
x shortcut get --format human <name>
```

Eliminar o atalho mac

```sh
x shortcut unset mac
```

Ativar o atalho mac

```sh
x shortcut enable mac
```

Desativar o atalho mac

```sh
x shortcut disable mac
```

Mudar o nome do atalho m para mcli

```sh
x shortcut rename m mcli
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shortcut set](/pt-pt/mod/shortcut/set.md) | Define o nome do atalho e a string do comando de destino |
| [x shortcut unset](/pt-pt/mod/shortcut/unset.md) | Eliminar um atalho |
| [x shortcut get](/pt-pt/mod/shortcut/get.md) | Obter o conteúdo da configuração de atalhos |
| [x shortcut cat](/pt-pt/mod/shortcut/cat.md) | Apresentar o conteúdo do ficheiro de configuração de atalhos |
| [x shortcut init](/pt-pt/mod/shortcut/init.md) | Inicializar os atalhos disponíveis para o ambiente atual |
| [x shortcut ls](/pt-pt/mod/shortcut/ls.md) | Listar todos os atalhos |
| [x shortcut rename](/pt-pt/mod/shortcut/rename.md) | Mudar o nome de um atalho |
| [x shortcut disable](/pt-pt/mod/shortcut/disable.md) | Desativar atalhos |
| [x shortcut enable](/pt-pt/mod/shortcut/enable.md) | Ativar atalhos |
| [x shortcut compile](/pt-pt/mod/shortcut/compile.md) | Compilar a configuração de atalhos em ficheiros de código específicos da shell |
| [x shortcut default](/pt-pt/mod/shortcut/default.md) | Repor para usar o ficheiro de configuração de atalhos predefinido |
| [x shortcut default_merge](/pt-pt/mod/shortcut/default_merge.md) | Fundir com o ficheiro de configuração de atalhos predefinido |
