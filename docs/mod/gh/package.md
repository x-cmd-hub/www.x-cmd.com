---
url: /mod/gh/package.md
---
# x gh package

GitHub packages management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | List packages by owner |
| [x gh package info](#x-gh-package-info) | Output packages info |
| [x gh package rm](#x-gh-package-rm) | Remove packages |
| [x gh package tag](#x-gh-package-tag) | packages tag management |


### x gh package ls

List packages by owner


- **Examples**:

List the container-related packages in Google's organization on GitHub

```sh
x gh package ls --owner google --package_type container
```

- **Usage**:

```sh
x gh package ls
```

### x gh package info

Output packages info


- **Examples**:

View information about the slo-generator package

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Usage**:

```sh
x gh package info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the package |


### x gh package rm

Remove packages


- **Examples**:

Remove the slo-generator package

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Usage**:

```sh
x gh package rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the package |


### x gh package tag

packages tag management


- **Examples**:

List all tags of slo-generator

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | List packages tag by owner |
| [x gh package tag info](#x-gh-package-tag-info) | Get owner packages tag info |
| [x gh package tag rm](#x-gh-package-tag-rm) | Remove owner packages tag |


### x gh package tag ls

List packages tag by owner


- **Usage**:

```sh
x gh package tag ls
```

### x gh package tag info

Get owner packages tag info


- **Examples**:

Get the tag for the slo-generator package, tag ID 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Usage**:

```sh
x gh package tag info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package version ID (obtain by `x gh package tag ls`) |


### x gh package tag rm

Remove owner packages tag


- **Examples**:

Remove the tag for the slo-generator package, tag ID 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Usage**:

```sh
x gh package tag rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package version ID (obtain by `x gh package tag ls`) |
