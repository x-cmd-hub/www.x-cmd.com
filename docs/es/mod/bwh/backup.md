---
url: /es/mod/bwh/backup.md
---
# x bwh backup

Gestione las copias de seguridad de su VPS.

## Ejemplos

Enumera todas las copias de seguridad disponibles para la VPS actual.

```sh
x bwh backup list
```

Copia la copia de seguridad identificada por `<backupToken>` a una instantánea.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Obtener la lista de copias de seguridad automáticas. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Copia la copia de seguridad identificada por Backuptoken en una instantánea restaurable. |


### x bwh backup list

Obtener la lista de copias de seguridad automáticas.


- **Uso**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Copia la copia de seguridad identificada por Backuptoken en una instantánea restaurable.


- **Uso**:

```sh
x bwh backup copytosnapshot
```