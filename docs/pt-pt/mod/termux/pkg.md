---
url: /pt-pt/mod/termux/pkg.md
---
# x termux pkg

Uma versão melhorada do comando pkg do Termux.

## Exemplos

Pesquisar e selecionar interativamente os pacotes a instalar, equivalente a executar x termux pkg --fz

```sh
x termux pkg
```

Instalar o vim usando termux pkg

```sh
x termux pkg install vim
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | Gerir e trocar as fontes de software; equivalente ao comando termux-change-repo |
| [x termux pkg snap](#x-termux-pkg-snap) | Instalar automaticamente no Termux os pacotes em falta e executar o comando desejado. Útil para usar comandos rapidamente sem instalação manual. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | Remover todos os pacotes obsoletos do cache do apt |
| [x termux pkg clean](#x-termux-pkg-clean) | Remover todos os pacotes do cache do apt |
| [x termux pkg files](#x-termux-pkg-files) | Mostrar todos os ficheiros instalados pelos pacotes |
| [x termux pkg install](#x-termux-pkg-install) | Instalar os pacotes especificados |
| [x termux pkg list-all](#x-termux-pkg-list-all) | Listar todos os pacotes disponíveis nos repositórios |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | Listar os pacotes instalados |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | Reinstalar os pacotes instalados especificados na versão mais recente |
| [x termux pkg search](#x-termux-pkg-search) | Pesquisar pacotes por consulta, por exemplo por nome ou parte da descrição |
| [x termux pkg show](#x-termux-pkg-show) | Mostrar metadados básicos, como dependências |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | Desinstalar os pacotes especificados. Os ficheiros de configuração serão mantidos |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | Atualizar todos os pacotes instalados para a versão mais recente |
| [x termux pkg update](#x-termux-pkg-update) | Atualizar as bases de dados do apt a partir dos repositórios configurados |
| [x termux pkg help](#x-termux-pkg-help) | Mostrar as informações de ajuda do comando pkg |


### x termux pkg mirror

Gerir e trocar as fontes de software; equivalente ao comando termux-change-repo


- **Utilização**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Instalar automaticamente no Termux os pacotes em falta e executar o comando desejado. Útil para usar comandos rapidamente sem instalação manual.


- **Utilização**:

```sh
x termux pkg snap <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | comando desejado |


### x termux pkg autoclean

Remover todos os pacotes obsoletos do cache do apt


- **Utilização**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

Remover todos os pacotes do cache do apt


- **Utilização**:

```sh
x termux pkg clean
```

### x termux pkg files

Mostrar todos os ficheiros instalados pelos pacotes


- **Utilização**:

```sh
x termux pkg files <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | pacotes |


### x termux pkg install

Instalar os pacotes especificados


- **Utilização**:

```sh
x termux pkg install|i <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | pacotes |


### x termux pkg list-all

Listar todos os pacotes disponíveis nos repositórios


- **Utilização**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

Listar os pacotes instalados


- **Utilização**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

Reinstalar os pacotes instalados especificados na versão mais recente


- **Utilização**:

```sh
x termux pkg reinstall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | pacotes |


### x termux pkg search

Pesquisar pacotes por consulta, por exemplo por nome ou parte da descrição


- **Utilização**:

```sh
x termux pkg search <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | consulta |


### x termux pkg show

Mostrar metadados básicos, como dependências


- **Utilização**:

```sh
x termux pkg show <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | pacotes |


### x termux pkg uninstall

Desinstalar os pacotes especificados. Os ficheiros de configuração serão mantidos


- **Utilização**:

```sh
x termux pkg uninstall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | pacotes |


### x termux pkg upgrade

Atualizar todos os pacotes instalados para a versão mais recente


- **Utilização**:

```sh
x termux pkg upgrade
```

### x termux pkg update

Atualizar as bases de dados do apt a partir dos repositórios configurados


- **Utilização**:

```sh
x termux pkg update
```

### x termux pkg help

Mostrar as informações de ajuda do comando pkg


- **Utilização**:

```sh
x termux pkg help
```