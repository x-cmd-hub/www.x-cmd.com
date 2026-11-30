---
url: /mod/env/var.md
---
# x env var

Backup or recover environment

## Examples

Restore HELLO environment variables for backup

```sh
x env var recover HELLO
```

Restore the environment recorded by all variables

```sh
x env var recoverall
```

Record the PATH of the current node and java in variables called np and jp; Back up the node environment

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Restore the environment recorded in np and jp variables

```sh
x env var recover np jp
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Backup environment variables |
| [x env var get_backup](#x-env-var-get-backup) | Viewing the values of backed up environment variables |


### x env var backup

Backup environment variables


- **Usage**:

```sh
x env var backup
```

### x env var get_backup

Viewing the values of backed up environment variables


- **Usage**:

```sh
x env var get_backup
```