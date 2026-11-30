---
url: /mod/pkg/link.md
---
# x pkg link

Enable the pkg package globally by symlinking its shim executables into pkg's shared bin directory, which is already on the global PATH

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Register the specified pkg package to the global environment |
| [x pkg link rm](#x-pkg-link-rm) | Unregister the specified pkg package from the global environment |
| [x pkg link exist](#x-pkg-link-exist) | Check whether the specified pkg package has been registered in the global environment |
| [x pkg link ls](#x-pkg-link-ls) | List pkg packages registered to the global environment |


### x pkg link add

Register the specified pkg package to the global environment


- **Usage**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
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


### x pkg link rm

Unregister the specified pkg package from the global environment


- **Usage**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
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


### x pkg link exist

Check whether the specified pkg package has been registered in the global environment


- **Usage**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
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


### x pkg link ls

List pkg packages registered to the global environment


- **Usage**:

```sh
x pkg link ls [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |
