---
url: /pt-br/mod/luarocks.md
---
# x luarocks

Módulo de extensão para luarocks


::: tip
Execute `x luarocks help` para obter a ajuda dos comandos nativos do luarocks
:::


## Exemplo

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



`x luarocks` é um módulo aprimorado do comando luarocks. Este módulo é usado principalmente para simplificar a configuração de instalação do luarocks e melhorar a experiência de uso do luarocks.



## Versão do luarocks usada pelo módulo x luarocks



Por padrão, o `x luarocks` invoca o luarocks que o usuário está usando no momento. Se o luarocks não estiver disponível no ambiente do usuário, o módulo `x luarocks` instala e invoca o [luarocks fornecido pelo sistema de pacotes pkg do x-cmd](https://x-cmd.com/pkg/luarocks), que é a versão 3.11.0 do luarocks.



O luarocks fornecido pelo sistema de pacotes pkg do x-cmd usa por padrão o lua 5.4.6 fornecido pelo próprio sistema pkg do x-cmd. Os usuários podem ajustar a configuração correspondente do luarocks para escolher outras versões do lua.

Nas **plataformas Windows**, o luarocks fornecido pelo sistema pkg do x-cmd é o luarocks pré-compilado oficial do LuaRocks;

Nas **plataformas Linux** e nas **plataformas MacOS**, o sistema pkg do x-cmd baixa o código-fonte oficial do LuaRocks e usa o [make fornecido pelo cosmo](https://x-cmd.com/mod/cosmo) para compilar e instalar o luarocks.



## Lidar com as dependências da funcionalidade luarocks install, como gcc, unzip etc.



Por padrão, o `x luarocks install` chama o gcc, o unzip e outras ferramentas que o usuário está usando no momento. Se essas ferramentas não estiverem disponíveis no ambiente do usuário, oferecemos o `x lua ensurecc` + `x cosmo use unzip` como solução alternativa. Essa solução monta rápido o ambiente para o usuário sem precisar de **privilégios de root**, e funciona nas **plataformas Windows**, nas **plataformas Linux** e nas **plataformas MacOS**.

Para mais detalhes sobre o `x lua ensurecc` e o `x cosmo use unzip`, visite o [x-cmd mod](https://x-cmd.com/mod/).

## Uso

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `luarocks` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | Exibir no navegador informações sobre o luarocks ou módulos Lua |
| [x luarocks install](#x-luarocks-install) | Instalar módulos Lua |
| [x luarocks proxy](#x-luarocks-proxy) | Exibir ou alterar o proxy atual usado pelo luarocks |
| [x luarocks admin](#x-luarocks-admin) | Gerenciar repositórios do LuaRocks usando luarocks-admin |
| [x luarocks help](#x-luarocks-help) | Mostrar a ajuda dos comandos. |
| [x luarocks completion](#x-luarocks-completion) | Emitir um script de conclusão automática do shell. |
| [x luarocks build](#x-luarocks-build) | Construir/compilar um rock. |
| [x luarocks config](#x-luarocks-config) | Consultar informações sobre a configuração do LuaRocks. |
| [x luarocks doc](#x-luarocks-doc) | Mostrar a documentação de um rock instalado. |
| [x luarocks download](#x-luarocks-download) | Baixar um ficheiro de rock específico de um servidor de rocks. |
| [x luarocks init](#x-luarocks-init) | Inicializar um diretório para um projeto Lua usando o LuaRocks. |
| [x luarocks lint](#x-luarocks-lint) | Verificar a sintaxe de um rockspec. |
| [x luarocks list](#x-luarocks-list) | Listar os rocks atualmente instalados. |
| [x luarocks make](#x-luarocks-make) | Compilar o pacote no diretório atual usando um rockspec. |
| [x luarocks new_version](#x-luarocks-new-version) | Escrever automaticamente um rockspec para uma nova versão de um rock. |
| [x luarocks pack](#x-luarocks-pack) | Criar um rock empacotando fontes ou binários. |
| [x luarocks path](#x-luarocks-path) | Retornar o caminho de pacotes configurado atualmente. |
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

Exibir no navegador informações sobre o luarocks ou módulos Lua


- **Uso**:

```sh
x luarocks open [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--home` | Ver a página inicial oficial do luarocks |
| `--gh` | Ver o repositório GitHub do luarocks |
| `--search` | Pesquisar módulos Lua no luarocks |


### x luarocks install

Instalar módulos Lua


- **Uso**:

```sh
x luarocks install|i <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Módulos Lua |


### x luarocks proxy

Exibir ou alterar o proxy atual usado pelo luarocks


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | Listar o proxy usado pelo luarocks |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Definir o proxy usado pelo luarocks |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Remover o proxy usado pelo luarocks |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Definir um proxy válido apenas para o Shell atual |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Remover um proxy válido apenas para o Shell atual |


### x luarocks proxy ls

Listar o proxy usado pelo luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Definir o proxy usado pelo luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Remover o proxy usado pelo luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Definir um proxy válido apenas para o Shell atual


- **Uso**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Remover um proxy válido apenas para o Shell atual


- **Uso**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

Gerenciar repositórios do LuaRocks usando luarocks-admin


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Mostrar a ajuda dos comandos. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Emitir um script de conclusão automática do shell. |
| [x luarocks admin add](#x-luarocks-admin-add) | Adicionar um rock ou rockspec a um servidor de rocks. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Compilar um ficheiro de manifesto para um repositório. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Atualizar o cache local de um servidor de rocks remoto. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Remover um rock ou rockspec de um servidor de rocks. |


### x luarocks admin help

Mostrar a ajuda dos comandos.


- **Uso**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Emitir um script de conclusão automática do shell.


- **Uso**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Adicionar um rock ou rockspec a um servidor de rocks.


- **Uso**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Compilar um ficheiro de manifesto para um repositório.


- **Uso**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Atualizar o cache local de um servidor de rocks remoto.


- **Uso**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Remover um rock ou rockspec de um servidor de rocks.


- **Uso**:

```sh
x luarocks admin remove
```

### x luarocks help

Mostrar a ajuda dos comandos.


- **Uso**:

```sh
x luarocks help
```

### x luarocks completion

Emitir um script de conclusão automática do shell.


- **Uso**:

```sh
x luarocks completion
```

### x luarocks build

Construir/compilar um rock.


- **Uso**:

```sh
x luarocks build
```

### x luarocks config

Consultar informações sobre a configuração do LuaRocks.


- **Uso**:

```sh
x luarocks config
```

### x luarocks doc

Mostrar a documentação de um rock instalado.


- **Uso**:

```sh
x luarocks doc
```

### x luarocks download

Baixar um ficheiro de rock específico de um servidor de rocks.


- **Uso**:

```sh
x luarocks download
```

### x luarocks init

Inicializar um diretório para um projeto Lua usando o LuaRocks.


- **Uso**:

```sh
x luarocks init
```

### x luarocks lint

Verificar a sintaxe de um rockspec.


- **Uso**:

```sh
x luarocks lint
```

### x luarocks list

Listar os rocks atualmente instalados.


- **Uso**:

```sh
x luarocks list
```

### x luarocks make

Compilar o pacote no diretório atual usando um rockspec.


- **Uso**:

```sh
x luarocks make
```

### x luarocks new_version

Escrever automaticamente um rockspec para uma nova versão de um rock.


- **Uso**:

```sh
x luarocks new_version
```

### x luarocks pack

Criar um rock empacotando fontes ou binários.


- **Uso**:

```sh
x luarocks pack
```

### x luarocks path

Retornar o caminho de pacotes configurado atualmente.


- **Uso**:

```sh
x luarocks path
```

### x luarocks purge

Remover todos os rocks instalados de uma árvore.


- **Uso**:

```sh
x luarocks purge
```

### x luarocks remove

Desinstalar um rock.


- **Uso**:

```sh
x luarocks remove
```

### x luarocks search

Consultar os servidores do LuaRocks.


- **Uso**:

```sh
x luarocks search
```

### x luarocks show

Mostrar informações sobre um rock instalado.


- **Uso**:

```sh
x luarocks show
```

### x luarocks test

Executar a suíte de testes no diretório atual.


- **Uso**:

```sh
x luarocks test
```

### x luarocks unpack

Descompactar o conteúdo de um rock.


- **Uso**:

```sh
x luarocks unpack
```

### x luarocks upload

Enviar um rockspec para o repositório público de rocks.


- **Uso**:

```sh
x luarocks upload
```

### x luarocks which

Indicar qual ficheiro corresponde a um nome de módulo.


- **Uso**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Escrever um modelo para um ficheiro rockspec.


- **Uso**:

```sh
x luarocks write_rockspec
```