---
url: /mod/pkg/path.md
---
# x pkg path

Enable the pkg package by adding its bin directory to the PATH of the current environment, effective only in the current shell session

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Register the specified pkg package in the current environment |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Unregister the specified pkg package from the current environment |
| [x pkg path add](#x-pkg-path-add) | Register the specified pkg package in the current environment |
| [x pkg path rm](#x-pkg-path-rm) | Unregister the specified pkg package from the current environment |


### x pkg path --activate

Register the specified pkg package in the current environment


- **Usage**:

```sh
x pkg path --activate [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


### x pkg path --deactivate

Unregister the specified pkg package from the current environment


- **Usage**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


### x pkg path add

Register the specified pkg package in the current environment


- **Usage**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package name |
| `#2` | package version, if not specified, the default version is used |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sociality` |  | Set sociality for the specified pkg package, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


### x pkg path rm

Unregister the specified pkg package from the current environment


- **Usage**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package name |
| `#2` | package version, if not specified, the default version is used |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |
