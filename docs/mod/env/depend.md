---
url: /mod/env/depend.md
---
# x env depend

Check package dependencies

## Examples

Find which installed packages depend on node

```sh
x env depend dependency node
```

Find dependencies for the ts-node package

```sh
x env depend dependent ts-node
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | Find dependencies of a specified package |
| [x env depend dependency](#x-env-depend-dependency) | Find installed packages that depend on a specified software |


### x env depend dependent

Find dependencies of a specified package


- **Usage**:

```sh
x env depend dependent
```

### x env depend dependency

Find installed packages that depend on a specified software


- **Usage**:

```sh
x env depend dependency
```