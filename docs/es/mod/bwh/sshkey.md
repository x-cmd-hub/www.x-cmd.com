---
url: /es/mod/bwh/sshkey.md
---
# x bwh sshkey

Gestione las claves SSH de su VPS.

## Ejemplos

Recupera y muestra la clave SSH asociada a la VPS actual.

```sh
x bwh sshkey get
```

Actualiza la clave SSH de la VPS actual.  Proporcione la nueva clave SSH como argumento.

```sh
x bwh sshkey update <new_sshkey>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Actualizar las claves SSH por VM en Hypervisor Vault. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Obtener las claves SSH almacenadas en Hypervisor Vault, así como las almacenadas en el Portal de Facturación. |


### x bwh sshkey update

Actualizar las claves SSH por VM en Hypervisor Vault.


- **Uso**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Obtener las claves SSH almacenadas en Hypervisor Vault, así como las almacenadas en el Portal de Facturación.


- **Uso**:

```sh
x bwh sshkey get
```