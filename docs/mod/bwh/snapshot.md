---
url: /mod/bwh/snapshot.md
---
# x bwh snapshot

Manage snapshots of your VPS.

## Examples

Lists all available snapshots for the current VPS.

```sh
x bwh snapshot list
```

Creates a new snapshot with the given description.

```sh
x bwh snapshot create <description>
```

Deletes the specified snapshot.

```sh
x bwh snapshot delete <fileName>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Create a snapshot. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Get list of snapshots. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Delete snapshot by fileName. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Restores snapshot by fileName. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Set or remove sticky attribute. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Disables the ability to set or remove sticky properties |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Generates a token with which the snapshot can be transferred to another instance. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Imports a snapshot from another instance identified by VEID and Token. |


### x bwh snapshot create

Create a snapshot.


- **Usage**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Get list of snapshots.


- **Usage**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Delete snapshot by fileName.


- **Usage**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Restores snapshot by fileName.


- **Usage**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Set or remove sticky attribute.


- **Usage**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Disables the ability to set or remove sticky properties


- **Usage**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Generates a token with which the snapshot can be transferred to another instance.


- **Usage**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Imports a snapshot from another instance identified by VEID and Token.


- **Usage**:

```sh
x bwh snapshot import
```