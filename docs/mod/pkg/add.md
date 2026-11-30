---
url: /mod/pkg/add.md
---
# x pkg add

Install and deploy the specified package

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | Download and migrate the specified compiled and packaged package |


### x pkg add --prebuild

Download and migrate the specified compiled and packaged package


- **Usage**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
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
