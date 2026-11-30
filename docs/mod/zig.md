---
url: /mod/zig.md
---
# x zig

zig command enhancements


::: tip
Run `x zig help` to get help for zig native commands
:::


## Examples

Initialize C compilation

```sh
x zig initcc
```

List available zig packages

```sh
x zig pm la
```

Output the build.zig.zon file in YAML format

```sh
< build.zig.zon  x zig zon toyml
```

Reformat Zig code into canonical form

```sh
x zig fmt path/to/file.zig
```

Compile the project in the current directory

```sh
x zig build
```
## Targeting v0.12



This module is designed with v0.12 in mind and will cease support for previous versions. The decision is driven by several factors:


- In our practical usage (primarily for compiling and installing third-party libraries with Lua and LuaRocks), version v0.12 will address some of the compilation failures on macOS that were present in v0.11.
- It's worth noting that there are interface differences in subcommands between zig v0.11 and v0.12. Considering zig is still undergoing rapid iteration, and current zig users are likely to swiftly migrate to v0.12, we decisively chose v0.12 as the design target.
- We've observed that many zig projects directly adopt the zig master version rather than stable releases.
- Zig 0.12 itself introduces numerous new features, details of which can be found [zig pkg](/pkg/zig.md).



It's worth noting that while the module is designed with v0.12 in mind, the x-cmd/pkg still offers downloads and installations for v0.11, ensuring users can continue to use it seamlessly:


```sh
x env use zig=v0.11.0
zig run hi.zig          # Usage remains normal
```



## Goals and Current Status



This module is still in the early stages of development and currently employs the x-cmd library to enhance zig in the following three aspects:


- Zig code can be rapidly deployed and executed:
  - Users simply need to run `x hi.zig` to execute Zig files.
  - For users of the hub, Zig files stored on the hub can be executed directly using `x {username}:hi.zig`. For more about the hub, please refer to [hub](https://hub.x-cmd.com).
- Simulating a C compiler environment with Zig: `x zig initcc`.
- Enhanced visualization of Zig commands:
  - `x zig zen`.
  - `x zig target`.



As our understanding of Zig deepens, we'll continue to enhance Zig's functionality, providing a better development experience for Zig developers.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | Find common Zig packages |
| [x zig zon](#x-zig-zon) | Output the build.zig.zon file in YAML format |
| [x zig target](#x-zig-target) | List available compilation targets |
| [x zig initcc](#x-zig-initcc) | Initialize C compilation |
| [x zig zen](#x-zig-zen) | Print Zen of Zig and exit |
| [x zig help](#x-zig-help) | Print help for zig native commands |
| [x zig build](#x-zig-build) | Build project from build.zig |
| [x zig fetch](#x-zig-fetch) | Copy a package into global cache and print its hash |
| [x zig init](#x-zig-init) | Initialize a Zig package in the current directory |
| [x zig build-exe](#x-zig-build-exe) | Create executable from source or object files |
| [x zig build-lib](#x-zig-build-lib) | Create library from source or object files |
| [x zig build-obj](#x-zig-build-obj) | Create object from source or object files |
| [x zig test](#x-zig-test) | Create and run a test build |
| [x zig run](#x-zig-run) | Create executable and run immediately |
| [x zig ast-check](#x-zig-ast-check) | Look for simple compile errors in any set of files |
| [x zig fmt](#x-zig-fmt) | Reformat Zig source into canonical form |
| [x zig reduce](#x-zig-reduce) | Minimize a bug report |
| [x zig translate-c](#x-zig-translate-c) | Convert C code to Zig code |
| [x zig ar](#x-zig-ar) | Use Zig as a drop-in archiver |
| [x zig cc](#x-zig-cc) | Use Zig as a drop-in C compiler |
| [x zig c++](#x-zig-c) | Use Zig as a drop-in C++ compiler |
| [x zig dlltool](#x-zig-dlltool) | Use Zig as a drop-in dlltool.exe |
| [x zig lib](#x-zig-lib) | Use Zig as a drop-in lib.exe |
| [x zig ranlib](#x-zig-ranlib) | Use Zig as a drop-in ranlib |
| [x zig objcopy](#x-zig-objcopy) | Use Zig as a drop-in objcopy |
| [x zig rc](#x-zig-rc) | Use Zig as a drop-in rc.exe |
| [x zig env](#x-zig-env) | Print lib path, std path, cache directory, and version |
| [x zig std](#x-zig-std) | View standard library documentation in a browser |
| [x zig libc](#x-zig-libc) | Display native libc paths file or validate one |
| [x zig version](#x-zig-version) | Print version number and exit |


### x zig pm

Find common Zig packages


- **Examples**:

List available zig packages

```sh
x zig pm la
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | List available packages |
| [x zig pm ls](#x-zig-pm-ls) | View information for the local build.zig.zon file |
| [x zig pm info](#x-zig-pm-info) | View information for the specified package |
| [x zig pm lsv](#x-zig-pm-lsv) | List the version information for the specified package |


### x zig pm la

List available packages


- **Usage**:

```sh
x zig pm la [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | Output in JSON format |
| `-c`, `--csv` | Output in CSV format |
| `--app` | View a list of all available packages interactively |


### x zig pm ls

View information for the local build.zig.zon file


- **Usage**:

```sh
x zig pm ls
```

### x zig pm info

View information for the specified package


- **Usage**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | Output in JSON format |
| `-y`, `--yml` | Output in YAML format |


### x zig pm lsv

List the version information for the specified package


- **Usage**:

```sh
x zig pm lsv
```

### x zig zon

Output the build.zig.zon file in YAML format


- **Examples**:

Output the build.zig.zon file in YAML format

```sh
< build.zig.zon  x zig zon toyml
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | Convert to JSON format |
| [x zig zon toyml](#x-zig-zon-toyml) | Convert to YAML format |


### x zig zon tojson

Convert to JSON format


- **Usage**:

```sh
x zig zon tojson
```

### x zig zon toyml

Convert to YAML format


- **Usage**:

```sh
x zig zon toyml
```

### x zig target

List available compilation targets


- **Usage**:

```sh
x zig target|targets [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--nv` | View with interactive UI |
| `--json` | Output in JSON format |
| `--yml` | Output in YML format |


### x zig initcc

Initialize C compilation


- **Usage**:

```sh
x zig initcc
```

### x zig zen

Print Zen of Zig and exit


- **Usage**:

```sh
x zig zen
```

### x zig help

Print help for zig native commands


- **Usage**:

```sh
x zig help
```

### x zig build

Build project from build.zig


- **Usage**:

```sh
x zig build
```

### x zig fetch

Copy a package into global cache and print its hash


- **Usage**:

```sh
x zig fetch|f
```

### x zig init

Initialize a Zig package in the current directory


- **Usage**:

```sh
x zig init
```

### x zig build-exe

Create executable from source or object files


- **Usage**:

```sh
x zig build-exe
```

### x zig build-lib

Create library from source or object files


- **Usage**:

```sh
x zig build-lib
```

### x zig build-obj

Create object from source or object files


- **Usage**:

```sh
x zig build-obj
```

### x zig test

Create and run a test build


- **Usage**:

```sh
x zig test
```

### x zig run

Create executable and run immediately


- **Usage**:

```sh
x zig run
```

### x zig ast-check

Look for simple compile errors in any set of files


- **Usage**:

```sh
x zig ast-check
```

### x zig fmt

Reformat Zig source into canonical form


- **Usage**:

```sh
x zig fmt
```

### x zig reduce

Minimize a bug report


- **Usage**:

```sh
x zig reduce
```

### x zig translate-c

Convert C code to Zig code


- **Usage**:

```sh
x zig translate-c
```

### x zig ar

Use Zig as a drop-in archiver


- **Usage**:

```sh
x zig ar
```

### x zig cc

Use Zig as a drop-in C compiler


- **Usage**:

```sh
x zig cc
```

### x zig c++

Use Zig as a drop-in C++ compiler


- **Usage**:

```sh
x zig c++
```

### x zig dlltool

Use Zig as a drop-in dlltool.exe


- **Usage**:

```sh
x zig dlltool
```

### x zig lib

Use Zig as a drop-in lib.exe


- **Usage**:

```sh
x zig lib
```

### x zig ranlib

Use Zig as a drop-in ranlib


- **Usage**:

```sh
x zig ranlib
```

### x zig objcopy

Use Zig as a drop-in objcopy


- **Usage**:

```sh
x zig objcopy
```

### x zig rc

Use Zig as a drop-in rc.exe


- **Usage**:

```sh
x zig rc
```

### x zig env

Print lib path, std path, cache directory, and version


- **Usage**:

```sh
x zig env
```

### x zig std

View standard library documentation in a browser


- **Usage**:

```sh
x zig std
```

### x zig libc

Display native libc paths file or validate one


- **Usage**:

```sh
x zig libc
```

### x zig version

Print version number and exit


- **Usage**:

```sh
x zig version
```