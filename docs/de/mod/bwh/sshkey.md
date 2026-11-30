---
url: /de/mod/bwh/sshkey.md
---
# x bwh sshkey

Verwalten Sie die SSH-Schlüssel Ihrer VPS.

## Beispiele

Ruft den SSH-Schlüssel der aktuellen VPS ab und zeigt ihn an.

```sh
x bwh sshkey get
```

Aktualisiert den SSH-Schlüssel der aktuellen VPS.  Geben Sie den neuen SSH-Schlüssel als Argument an.

```sh
x bwh sshkey update <new_sshkey>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | VM-spezifische SSH-Schlüssel im Hypervisor Vault aktualisieren. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | SSH-Schlüssel aus Hypervisor Vault sowie die im Billing Portal gespeicherten abrufen. |


### x bwh sshkey update

VM-spezifische SSH-Schlüssel im Hypervisor Vault aktualisieren.


- **Verwendung**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

SSH-Schlüssel aus Hypervisor Vault sowie die im Billing Portal gespeicherten abrufen.


- **Verwendung**:

```sh
x bwh sshkey get
```