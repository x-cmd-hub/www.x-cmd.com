---
url: /pt-br/mod/bwh/backup.md
---
# x bwh backup

Gerencie os backups da sua VPS.

## Exemplo

Lista todos os backups disponíveis para a VPS atual.

```sh
x bwh backup list
```

Copia o backup identificado por `<backupToken>` para um snapshot.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Obter a lista de backups automáticos. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Copia o backup identificado pelo Backuptoken para um Snapshot restaurável. |


### x bwh backup list

Obter a lista de backups automáticos.


- **Uso**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Copia o backup identificado pelo Backuptoken para um Snapshot restaurável.


- **Uso**:

```sh
x bwh backup copytosnapshot
```