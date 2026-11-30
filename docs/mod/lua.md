---
url: /mod/lua.md
---
# x lua

Module used to improve the Lua development experience, adding common functions needed to develop Lua projects

## Examples

Run the lua code

```sh
x lua ./hi.lua
```

Initialize lua project

```sh
x lua init
```

Install lua-cjson modules (using luarocks)

```sh
x lua i lua-cjson
```

Check lua code

```sh
x lua check ./hi.lua
```
## Introduction



`x lua` is a module aimed at enhancing the Lua development experience. It is compatible with platforms such as Windows, Linux, macOS, etc., and provides commonly needed functionalities for Lua projects, such as initializing Lua projects, downloading and installing Lua extensions, checking Lua code syntax, and formatting Lua code.



## Lua Version Used by x lua



`x lua` defaults to using the Lua version currently being used by the user. If Lua is not available in the user's environment, the `x lua` module will install and invoke [Lua provided by the x-cmd pkg system](https://x-cmd.com/pkg/lua), which is compiled by the x-cmd team, version 5.4.6. The process of compiling Lua by the x-cmd team mainly follows the practices of [LuaBinaries](https://luabinaries.sourceforge.net/) and [Homebrew](https://brew.sh/), aiming to stay consistent with the Lua community.



## Consideration of LUA_PATH and LUA_CPATH by x-cmd


1. For `LUA_PATH`, 6 levels of directories are set, prioritized from high to low as follows:
   - `./`: Current directory where Lua is executed.
   - `./lua_modules/`: Directory for Lua modules in the current Lua project.
   - `$LUA_PATH_WS/`: Lua workspace directory. Default value is empty unless specified by the user.
   - `$HOME/.luarocks/share/lua/`: Directory for global Lua modules in luarocks.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: Directory for Lua modules of the x-cmd Lua module.
   - `;;`: Default paths of the original LUA_PATH.


2. For `LUA_CPATH`, 5 levels of directories are set, prioritized from high to low as follows:
   - `./`: Current directory where Lua is executed.
   - `./lua_modules/`: Directory for Lua lib in the current Lua project.
   - `$LUA_PATH_WS/`: Lua workspace directory. Default value is empty unless specified by the user.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: Directory for global Lua lib in luarocks.
   - `usr/local/lib/lua/$LUA_version/`: Directory for system Lua lib storage.


3. For `.so`, `.dll`, and `.dylib` files, we have made additional adjustments to `LUA_CPATH`:
   - On Linux platforms, Lua can locate `.so` files in the 5-level directories set by `LUA_CPATH`.
   - On macOS platforms, Lua can locate `.so` and `.dylib` files in the 5-level directories set by `LUA_CPATH`.
   - On Windows platforms, Lua can locate `.dll` files in the 5-level directories set by `LUA_CPATH`.



## Development Progress of x lua



The development of the `x lua` module by the x-cmd team is in the preliminary stage, and we are continuously exploring better solutions. Currently implemented features (such as initializing Lua projects, downloading and installing Lua modules, checking Lua code syntax) mainly rely on the `x luarocks` module and third-party Lua extensions.

## Usage

```sh
x lua [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | lua script |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Run the lua interpreter |
| [x lua --luac](#x-lua-luac) | compile lua code |
| [x lua init](#x-lua-init) | Initialize lua project |
| [x lua install](#x-lua-install) | Install Lua modules (using luarocks) |
| [x lua check](#x-lua-check) | Check lua code syntax format |
| [x lua format](#x-lua-format) | Format lua code |
| [x lua static](#x-lua-static) | Compile lua code into a single binary |


### x lua --exec

Run the lua interpreter


- **Usage**:

```sh
x lua --exec|run <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua script |


### x lua --luac

compile lua code


- **Usage**:

```sh
x lua --luac|c <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua script |


### x lua init

Initialize lua project


- **Usage**:

```sh
x lua init
```

### x lua install

Install Lua modules (using luarocks)


- **Usage**:

```sh
x lua install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Lua modules |


### x lua check

Check lua code syntax format


- **Usage**:

```sh
x lua check <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua script |


### x lua format

Format lua code


- **Usage**:

```sh
x lua format <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua script |


### x lua static

Compile lua code into a single binary


- **Usage**:

```sh
x lua static <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua script |
