---
url: /pt-pt/mod/luarocks.md
---
# x luarocks

Módulo de extensão para luarocks


::: tip
Executa `x luarocks help` para obter a ajuda dos comandos nativos do luarocks
:::


## Exemplos

Instalar módulos lua-cjson

```sh
x luarocks i lua-cjson
```

Remover módulos lua-cjson

```sh
x luarocks remove lua-cjson
```

Usar o servidor luarocks.cn para acelerar o acesso a https://luarocks.org

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## Introdução



`x luarocks` é um módulo melhorado do comando luarocks. Este módulo é usado principalmente para simplificar a configuração de instalação do luarocks e melhorar a experiência de uso do luarocks.



## Versão do luarocks usada pelo módulo x luarocks



Por defeito, o `x luarocks` invoca o luarocks que o utilizador está a usar no momento. Se o luarocks não estiver disponível no ambiente do utilizador, o módulo `x luarocks` instala e invoca o [luarocks fornecido pelo sistema de pacotes pkg do x-cmd](https://x-cmd.com/pkg/luarocks), que é a versão 3.11.0 do luarocks.



O luarocks fornecido pelo sistema de pacotes pkg do x-cmd usa por defeito o lua 5.4.6 fornecido pelo próprio sistema pkg do x-cmd. Os utilizadores podem ajustar a configuração correspondente do luarocks para escolher outras versões do lua.

Nas **plataformas Windows**, o luarocks fornecido pelo sistema pkg do x-cmd é o luarocks pré-compilado oficial do LuaRocks;

Nas **plataformas Linux** e nas **plataformas MacOS**, o sistema pkg do x-cmd descarrega o código-fonte oficial do LuaRocks e usa o [make fornecido pelo cosmo](https://x-cmd.com/mod/cosmo) para compilar e instalar o luarocks.



## Lidar com as dependências da funcionalidade luarocks install, como gcc, unzip etc.



Por defeito, o `x luarocks install` chama o gcc, o unzip e outras ferramentas que o utilizador está a usar no momento. Se essas ferramentas não estiverem disponíveis no ambiente do utilizador, oferecemos o `x lua ensurecc` + `x cosmo use unzip` como solução alternativa. Essa solução monta rápido o ambiente para o utilizador sem precisar de **privilégios de root**, e funciona nas **plataformas Windows**, nas **plataformas Linux** e nas **plataformas MacOS**.

Para mais detalhes sobre o `x lua ensurecc` e o `x cosmo use unzip`, visita o [x-cmd mod](https://x-cmd.com/mod/).

## Utilização

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `luarocks` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | Apresentar no navegador informações sobre o luarocks ou módulos Lua |
| [x luarocks install](#x-luarocks-install) | Instalar módulos Lua |
| [x luarocks proxy](#x-luarocks-proxy) | Apresentar ou alterar o proxy atual usado pelo luarocks |
| [x luarocks admin](#x-luarocks-admin) | Gerir repositórios do LuaRocks usando luarocks-admin |
| [x luarocks help](#x-luarocks-help) | Mostrar a ajuda dos comandos. |
| [x luarocks completion](#x-luarocks-completion) | Emitir um script de conclusão automática do shell. |
| [x luarocks build](#x-luarocks-build) | Construir/compilar um rock. |
| [x luarocks config](#x-luarocks-config) | Consultar informações sobre a configuração do LuaRocks. |
| [x luarocks doc](#x-luarocks-doc) | Mostrar a documentação de um rock instalado. |
| [x luarocks download](#x-luarocks-download) | Descarregar um ficheiro de rock específico de um servidor de rocks. |
| [x luarocks init](#x-luarocks-init) | Inicializar um diretório para um projeto Lua usando o LuaRocks. |
| [x luarocks lint](#x-luarocks-lint) | Verificar a sintaxe de um rockspec. |
| [x luarocks list](#x-luarocks-list) | Listar os rocks atualmente instalados. |
| [x luarocks make](#x-luarocks-make) | Compilar o pacote no diretório atual usando um rockspec. |
| [x luarocks new_version](#x-luarocks-new-version) | Escrever automaticamente um rockspec para uma nova versão de um rock. |
| [x luarocks pack](#x-luarocks-pack) | Criar um rock empacotando fontes ou binários. |
| [x luarocks path](#x-luarocks-path) | Devolver o caminho de pacotes configurado atualmente. |
| [x luarocks purge](#x-luarocks-purge) | Remover todos os rocks instalados de uma árvore. |
| [x luarocks remove](#x-luarocks-remove) | Desinstalar um rock. |
| [x luarocks search](#x-luarocks-search) | Consultar os servidores do LuaRocks. |
| [x luarocks show](#x-luarocks-show) | Mostrar informações sobre um rock instalado. |
| [x luarocks test](#x-luarocks-test) | Executar a suíte de testes no diretório atual. |
| [x luarocks unpack](#x-luarocks-unpack) | Descompactar o conteúdo de um rock. |
| [x luarocks upload](#x-luarocks-upload) | Enviar um rockspec para o repositório público de rocks. |
| [x luarocks which](#x-luarocks-which) | Indicar qual ficheiro corresponde a um nome de módulo. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | Escrever um modelo para um ficheiro rockspec. |


### x luarocks open

Apresentar no navegador informações sobre o luarocks ou módulos Lua


- **Utilização**:

```sh
x luarocks open [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--home` | Ver a página inicial oficial do luarocks |
| `--gh` | Ver o repositório GitHub do luarocks |
| `--search` | Pesquisar módulos Lua no luarocks |


### x luarocks install

Instalar módulos Lua


- **Utilização**:

```sh
x luarocks install|i <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Módulos Lua |


### x luarocks proxy

Apresentar ou alterar o proxy atual usado pelo luarocks


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | Listar o proxy usado pelo luarocks |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Definir o proxy usado pelo luarocks |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Remover o proxy usado pelo luarocks |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Definir um proxy válido apenas para a Shell atual |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Remover um proxy válido apenas para a Shell atual |


### x luarocks proxy ls

Listar o proxy usado pelo luarocks


- **Utilização**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Definir o proxy usado pelo luarocks


- **Utilização**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Remover o proxy usado pelo luarocks


- **Utilização**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Definir um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Remover um proxy válido apenas para a Shell atual


- **Utilização**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

Gerir repositórios do LuaRocks usando luarocks-admin


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Mostrar a ajuda dos comandos. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Emitir um script de conclusão automática do shell. |
| [x luarocks admin add](#x-luarocks-admin-add) | Adicionar um rock ou rockspec a um servidor de rocks. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Compilar um ficheiro de manifesto para um repositório. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Atualizar a cache local de um servidor de rocks remoto. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Remover um rock ou rockspec de um servidor de rocks. |


### x luarocks admin help

Mostrar a ajuda dos comandos.


- **Utilização**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Emitir um script de conclusão automática do shell.


- **Utilização**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Adicionar um rock ou rockspec a um servidor de rocks.


- **Utilização**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Compilar um ficheiro de manifesto para um repositório.


- **Utilização**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Atualizar a cache local de um servidor de rocks remoto.


- **Utilização**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Remover um rock ou rockspec de um servidor de rocks.


- **Utilização**:

```sh
x luarocks admin remove
```

### x luarocks help

Mostrar a ajuda dos comandos.


- **Utilização**:

```sh
x luarocks help
```

### x luarocks completion

Emitir um script de conclusão automática do shell.


- **Utilização**:

```sh
x luarocks completion
```

### x luarocks build

Construir/compilar um rock.


- **Utilização**:

```sh
x luarocks build
```

### x luarocks config

Consultar informações sobre a configuração do LuaRocks.


- **Utilização**:

```sh
x luarocks config
```

### x luarocks doc

Mostrar a documentação de um rock instalado.


- **Utilização**:

```sh
x luarocks doc
```

### x luarocks download

Descarregar um ficheiro de rock específico de um servidor de rocks.


- **Utilização**:

```sh
x luarocks download
```

### x luarocks init

Inicializar um diretório para um projeto Lua usando o LuaRocks.


- **Utilização**:

```sh
x luarocks init
```

### x luarocks lint

Verificar a sintaxe de um rockspec.


- **Utilização**:

```sh
x luarocks lint
```

### x luarocks list

Listar os rocks atualmente instalados.


- **Utilização**:

```sh
x luarocks list
```

### x luarocks make

Compilar o pacote no diretório atual usando um rockspec.


- **Utilização**:

```sh
x luarocks make
```

### x luarocks new_version

Escrever automaticamente um rockspec para uma nova versão de um rock.


- **Utilização**:

```sh
x luarocks new_version
```

### x luarocks pack

Criar um rock empacotando fontes ou binários.


- **Utilização**:

```sh
x luarocks pack
```

### x luarocks path

Devolver o caminho de pacotes configurado atualmente.


- **Utilização**:

```sh
x luarocks path
```

### x luarocks purge

Remover todos os rocks instalados de uma árvore.


- **Utilização**:

```sh
x luarocks purge
```

### x luarocks remove

Desinstalar um rock.


- **Utilização**:

```sh
x luarocks remove
```

### x luarocks search

Consultar os servidores do LuaRocks.


- **Utilização**:

```sh
x luarocks search
```

### x luarocks show

Mostrar informações sobre um rock instalado.


- **Utilização**:

```sh
x luarocks show
```

### x luarocks test

Executar a suíte de testes no diretório atual.


- **Utilização**:

```sh
x luarocks test
```

### x luarocks unpack

Descompactar o conteúdo de um rock.


- **Utilização**:

```sh
x luarocks unpack
```

### x luarocks upload

Enviar um rockspec para o repositório público de rocks.


- **Utilização**:

```sh
x luarocks upload
```

### x luarocks which

Indicar qual ficheiro corresponde a um nome de módulo.


- **Utilização**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Escrever um modelo para um ficheiro rockspec.


- **Utilização**:

```sh
x luarocks write_rockspec
```