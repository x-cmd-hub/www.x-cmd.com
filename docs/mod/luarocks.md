---
url: /mod/luarocks.md
---
# x luarocks

Enhancement module for luarocks


::: tip
Run `x luarocks help` to get help for luarocks native commands
:::


## Examples

Install lua-cjson modules

```sh
x luarocks i lua-cjson
```

Remove lua-cjson modules

```sh
x luarocks remove lua-cjson
```

Use luarocks.cn server to speed up access to https://luarocks.org

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## Introduction



`x luarocks` is an enhanced module for the luarocks command. This module is primarily used to simplify the installation configuration of luarocks and enhance the user experience of using luarocks.



## luarocks Version Used by the x luarocks Module



`x luarocks` by default invokes the luarocks currently being used by the user. If luarocks is not available in the user's environment, the `x luarocks` module will install and invoke [luarocks provided by the x-cmd pkg system](https://x-cmd.com/pkg/luarocks), which is luarocks version 3.11.0.



The luarocks provided by the x-cmd pkg system defaults to using lua 5.4.6 provided by the x-cmd pkg system. Users can adjust the corresponding configuration of luarocks to choose other versions of lua.

On **Windows platforms**, luarocks provided by the x-cmd pkg system is LuaRocks official precompiled luarocks;

On **Linux platforms** and **MacOS platforms**, the x-cmd pkg system downloads the LuaRocks official source code and uses [make provided by cosmo](https://x-cmd.com/mod/cosmo) to compile and install luarocks.



## Handling Dependencies of luarocks install Functionality such as gcc, unzip, etc.



`x luarocks install` by default calls the gcc, unzip, and other tools currently being used by the user. If these tools are not available in the user's environment, we provide `x lua ensurecc` + `x cosmo use unzip` as an alternative solution. This solution can quickly set up the environment for users without the need for **root privileges**, and it works on **Windows platforms**, **Linux platforms**, and **MacOS platforms**.

For detailed information about `x lua ensurecc` and `x cosmo use unzip`, please visit [x-cmd mod](https://x-cmd.com/mod/).

## Usage

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `luarocks` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | View information about luarocks or Lua modules on your browser |
| [x luarocks install](#x-luarocks-install) | Install Lua modules |
| [x luarocks proxy](#x-luarocks-proxy) | Display or change the current proxy used for luarocks |
| [x luarocks admin](#x-luarocks-admin) | Manage LuaRocks repositories using luarocks-admin |
| [x luarocks help](#x-luarocks-help) | Show help for commands. |
| [x luarocks completion](#x-luarocks-completion) | Output a shell completion script. |
| [x luarocks build](#x-luarocks-build) | Build/compile a rock. |
| [x luarocks config](#x-luarocks-config) | Query information about the LuaRocks configuration. |
| [x luarocks doc](#x-luarocks-doc) | Show documentation for an installed rock. |
| [x luarocks download](#x-luarocks-download) | Download a specific rock file from a rocks server. |
| [x luarocks init](#x-luarocks-init) | Initialize a directory for a Lua project using LuaRocks. |
| [x luarocks lint](#x-luarocks-lint) | Check syntax of a rockspec. |
| [x luarocks list](#x-luarocks-list) | List currently installed rocks. |
| [x luarocks make](#x-luarocks-make) | Compile package in current directory using a rockspec. |
| [x luarocks new_version](#x-luarocks-new-version) | Auto-write a rockspec for a new version of a rock. |
| [x luarocks pack](#x-luarocks-pack) | Create a rock, packing sources or binaries. |
| [x luarocks path](#x-luarocks-path) | Return the currently configured package path. |
| [x luarocks purge](#x-luarocks-purge) | Remove all installed rocks from a tree. |
| [x luarocks remove](#x-luarocks-remove) | Uninstall a rock. |
| [x luarocks search](#x-luarocks-search) | Query the LuaRocks servers. |
| [x luarocks show](#x-luarocks-show) | Show information about an installed rock. |
| [x luarocks test](#x-luarocks-test) | Run the test suite in the current directory. |
| [x luarocks unpack](#x-luarocks-unpack) | Unpack the contents of a rock. |
| [x luarocks upload](#x-luarocks-upload) | Upload a rockspec to the public rocks repository. |
| [x luarocks which](#x-luarocks-which) | Tell which file corresponds to a given module name. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | Write a template for a rockspec file. |


### x luarocks open

View information about luarocks or Lua modules on your browser


- **Usage**:

```sh
x luarocks open [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--home` | View the official homepage of luarocks |
| `--gh` | View the github repository of luarocks |
| `--search` | Search Lua modules in luarocks |


### x luarocks install

Install Lua modules


- **Usage**:

```sh
x luarocks install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Lua modules |


### x luarocks proxy

Display or change the current proxy used for luarocks


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | List the proxy used for luarocks |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Set the proxy used for luarocks |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Unset the proxy used for luarocks |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Unset a proxy that is only valid for the current Shell |


### x luarocks proxy ls

List the proxy used for luarocks


- **Usage**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Set the proxy used for luarocks


- **Usage**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Unset the proxy used for luarocks


- **Usage**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

Manage LuaRocks repositories using luarocks-admin


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Show help for commands. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Output a shell completion script. |
| [x luarocks admin add](#x-luarocks-admin-add) | Add a rock or rockspec to a rocks server. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Compile a manifest file for a repository. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Refresh local cache of a remote rocks server. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Remove a rock or rockspec from a rocks server. |


### x luarocks admin help

Show help for commands.


- **Usage**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Output a shell completion script.


- **Usage**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Add a rock or rockspec to a rocks server.


- **Usage**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Compile a manifest file for a repository.


- **Usage**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Refresh local cache of a remote rocks server.


- **Usage**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Remove a rock or rockspec from a rocks server.


- **Usage**:

```sh
x luarocks admin remove
```

### x luarocks help

Show help for commands.


- **Usage**:

```sh
x luarocks help
```

### x luarocks completion

Output a shell completion script.


- **Usage**:

```sh
x luarocks completion
```

### x luarocks build

Build/compile a rock.


- **Usage**:

```sh
x luarocks build
```

### x luarocks config

Query information about the LuaRocks configuration.


- **Usage**:

```sh
x luarocks config
```

### x luarocks doc

Show documentation for an installed rock.


- **Usage**:

```sh
x luarocks doc
```

### x luarocks download

Download a specific rock file from a rocks server.


- **Usage**:

```sh
x luarocks download
```

### x luarocks init

Initialize a directory for a Lua project using LuaRocks.


- **Usage**:

```sh
x luarocks init
```

### x luarocks lint

Check syntax of a rockspec.


- **Usage**:

```sh
x luarocks lint
```

### x luarocks list

List currently installed rocks.


- **Usage**:

```sh
x luarocks list
```

### x luarocks make

Compile package in current directory using a rockspec.


- **Usage**:

```sh
x luarocks make
```

### x luarocks new_version

Auto-write a rockspec for a new version of a rock.


- **Usage**:

```sh
x luarocks new_version
```

### x luarocks pack

Create a rock, packing sources or binaries.


- **Usage**:

```sh
x luarocks pack
```

### x luarocks path

Return the currently configured package path.


- **Usage**:

```sh
x luarocks path
```

### x luarocks purge

Remove all installed rocks from a tree.


- **Usage**:

```sh
x luarocks purge
```

### x luarocks remove

Uninstall a rock.


- **Usage**:

```sh
x luarocks remove
```

### x luarocks search

Query the LuaRocks servers.


- **Usage**:

```sh
x luarocks search
```

### x luarocks show

Show information about an installed rock.


- **Usage**:

```sh
x luarocks show
```

### x luarocks test

Run the test suite in the current directory.


- **Usage**:

```sh
x luarocks test
```

### x luarocks unpack

Unpack the contents of a rock.


- **Usage**:

```sh
x luarocks unpack
```

### x luarocks upload

Upload a rockspec to the public rocks repository.


- **Usage**:

```sh
x luarocks upload
```

### x luarocks which

Tell which file corresponds to a given module name.


- **Usage**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Write a template for a rockspec file.


- **Usage**:

```sh
x luarocks write_rockspec
```