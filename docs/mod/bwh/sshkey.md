---
url: /mod/bwh/sshkey.md
---
# x bwh sshkey

Manage SSH keys for your VPS.

## Examples

Retrieves and displays the SSH key associated with the current VPS.

```sh
x bwh sshkey get
```

Updates the SSH key for the current VPS.  Provide the new SSH key as an argument.

```sh
x bwh sshkey update <new_sshkey>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Update per-VM SSH keys in Hypervisor Vault. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Get SSH keys stored in Hypervisor Vault, as well as the ones stored in Billing Portal. |


### x bwh sshkey update

Update per-VM SSH keys in Hypervisor Vault.


- **Usage**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Get SSH keys stored in Hypervisor Vault, as well as the ones stored in Billing Portal.


- **Usage**:

```sh
x bwh sshkey get
```