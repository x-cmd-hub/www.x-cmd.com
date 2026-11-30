---
url: /mod/pkg.md
---
# x pkg

Manage all packages installed via x, including software, plugins, and languages. Supports searching, installing, linking, environment variable bootstrapping, and garbage collection.

## Examples

Install and deploy the default version of node

```sh
x pkg add node
```

List all downloadable versions of node

```sh
x pkg ls -a node
```

Symlink the shim executables of node v20.11.1 into pkg's shared bin directory to enable node globally

```sh
x pkg link node v20.11.1
```

Delete the specified pkg package

```sh
x pkg gc node
```

Update pkg software package information

```sh
x pkg update
```

Get the sociality of the default version of node

```sh
x pkg sociality get node
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg try](/mod/pkg/try.md) | Set the specified package to try in the context of the current shell session |
| [x pkg untry](/mod/pkg/untry.md) | Cancel the package currently being tryed in the shell session environment |
| [x pkg use](/mod/pkg/use.md) | Set the specified package to the global environment for use |
| [x pkg unuse](/mod/pkg/unuse.md) | Remove the environment where the specified package has use link |
| [x pkg upgrade](/mod/pkg/upgrade.md) | Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version |
| [x pkg add](/mod/pkg/add.md) | Install and deploy the specified package |
| [x pkg sociality](/mod/pkg/sociality.md) | Set the environment configuration mode (sociality) for the specified pkg package |
| [x pkg link](/mod/pkg/link.md) | Enable the pkg package globally by symlinking its shim executables into pkg's shared bin directory, which is already on the global PATH |
| [x pkg path](/mod/pkg/path.md) | Enable the pkg package by adding its bin directory to the PATH of the current environment, effective only in the current shell session |
| [x pkg boot](/mod/pkg/boot.md) | Setup necessary environment variables for the package. Such as JAVA_HOME for java |
| [x pkg unboot](/mod/pkg/unboot.md) | Clear the environment variables set by the pkg module for the package |
| [x pkg gc](/mod/pkg/gc.md) | Try to recycle pkg packages |
| [x pkg update](/mod/pkg/update.md) | Update metadata configuration files for all pkg packages |
| [x pkg info](/mod/pkg/info.md) | View package information for pkg |
| [x pkg which](/mod/pkg/which.md) | View bin file path |
| [x pkg default_version](/mod/pkg/default_version.md) | Search default version of an package |
| [x pkg ls](/mod/pkg/ls.md) | List all downloaded software |
| [x pkg ll](/mod/pkg/ll.md) | List all available packages in metadata |
| [x pkg xbin](/mod/pkg/xbin.md) | Generate wrapper functions for packages and display their bin paths |
