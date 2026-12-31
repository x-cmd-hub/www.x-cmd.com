---
url: /pt-br/mod/lua.md
---
# x lua

Módulo para melhorar a experiência de desenvolvimento em Lua, adicionando as funções comuns necessárias para projetos em Lua

## Exemplo

Executar o código Lua

```sh
x lua ./hi.lua
```

Inicializar projeto Lua

```sh
x lua init
```

Instalar módulos lua-cjson (usando luarocks)

```sh
x lua i lua-cjson
```

Verificar o código Lua

```sh
x lua check ./hi.lua
```
## Introdução



`x lua` é um módulo voltado a aprimorar a experiência de desenvolvimento em Lua. Ele é compatível com plataformas como Windows, Linux, macOS etc. e oferece funcionalidades usadas com frequência em projetos Lua, como inicializar projetos Lua, baixar e instalar extensões de Lua, verificar a sintaxe do código Lua e formatar o código Lua.



## Versão do Lua usada pelo x lua



Por padrão, o `x lua` usa a versão do Lua que o usuário está usando no momento. Se o Lua não estiver disponível no ambiente do usuário, o módulo `x lua` instala e invoca o [Lua fornecido pelo sistema de pacotes pkg do x-cmd](https://x-cmd.com/pkg/lua), compilado pela equipe do x-cmd, na versão 5.4.6. O processo de compilação do Lua pela equipe do x-cmd segue principalmente as práticas do [LuaBinaries](https://luabinaries.sourceforge.net/) e do [Homebrew](https://brew.sh/), buscando ficar consistente com a comunidade Lua.



## Consideração do LUA_PATH e do LUA_CPATH pelo x-cmd


1. Para o `LUA_PATH`, são definidos 6 níveis de diretórios, priorizados do mais alto para o mais baixo assim:
   - `./`: diretório atual onde o Lua é executado.
   - `./lua_modules/`: diretório de módulos Lua no projeto Lua atual.
   - `$LUA_PATH_WS/`: diretório do workspace Lua. O valor padrão é vazio, a não ser que o usuário indique.
   - `$HOME/.luarocks/share/lua/`: diretório de módulos Lua globais no luarocks.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: diretório de módulos Lua do módulo Lua do x-cmd.
   - `;;`: caminhos padrão do LUA_PATH original.


2. Para o `LUA_CPATH`, são definidos 5 níveis de diretórios, priorizados do mais alto para o mais baixo assim:
   - `./`: diretório atual onde o Lua é executado.
   - `./lua_modules/`: diretório de libs Lua no projeto Lua atual.
   - `$LUA_PATH_WS/`: diretório do workspace Lua. O valor padrão é vazio, a não ser que o usuário indique.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: diretório de libs Lua globais no luarocks.
   - `usr/local/lib/lua/$LUA_version/`: diretório de armazenamento das libs Lua do sistema.


3. Para os arquivos `.so`, `.dll` e `.dylib`, fizemos ajustes adicionais no `LUA_CPATH`:
   - Nas plataformas Linux, o Lua consegue localizar arquivos `.so` nos 5 níveis de diretórios definidos pelo `LUA_CPATH`.
   - Nas plataformas macOS, o Lua consegue localizar arquivos `.so` e `.dylib` nos 5 níveis de diretórios definidos pelo `LUA_CPATH`.
   - Nas plataformas Windows, o Lua consegue localizar arquivos `.dll` nos 5 níveis de diretórios definidos pelo `LUA_CPATH`.



## Progresso de desenvolvimento do x lua



O desenvolvimento do módulo `x lua` pela equipe do x-cmd está em fase inicial, e estamos continuamente explorando soluções melhores. Os recursos já implementados (como inicializar projetos Lua, baixar e instalar módulos Lua, verificar a sintaxe do código Lua) dependem principalmente do módulo `x luarocks` e de extensões Lua de terceiros.

## Uso

```sh
x lua [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Executar o interpretador de Lua |
| [x lua --luac](#x-lua-luac) | Compilar código Lua |
| [x lua init](#x-lua-init) | Inicializar projeto Lua |
| [x lua install](#x-lua-install) | Instalar módulos Lua (usando luarocks) |
| [x lua check](#x-lua-check) | Verificar a sintaxe e o formato do código Lua |
| [x lua format](#x-lua-format) | Formatar o código Lua |
| [x lua static](#x-lua-static) | Compilar o código Lua em um único binário |


### x lua --exec

Executar o interpretador de Lua


- **Uso**:

```sh
x lua --exec|run <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |


### x lua --luac

Compilar código Lua


- **Uso**:

```sh
x lua --luac|c <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |


### x lua init

Inicializar projeto Lua


- **Uso**:

```sh
x lua init
```

### x lua install

Instalar módulos Lua (usando luarocks)


- **Uso**:

```sh
x lua install|i <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | módulos Lua |


### x lua check

Verificar a sintaxe e o formato do código Lua


- **Uso**:

```sh
x lua check <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |


### x lua format

Formatar o código Lua


- **Uso**:

```sh
x lua format <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |


### x lua static

Compilar o código Lua em um único binário


- **Uso**:

```sh
x lua static <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | script Lua |
