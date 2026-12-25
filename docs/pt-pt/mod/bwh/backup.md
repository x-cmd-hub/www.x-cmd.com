---
url: /pt-pt/mod/bwh/backup.md
---
# x bwh backup

Gere os backups do teu VPS.

## Exemplos

Lista todos os backups disponíveis para o VPS atual.

```sh
x bwh backup list
```

Copia o backup identificado por `<backupToken>` para um snapshot.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Obter a lista de backups automáticos. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Copia o backup identificado pelo Backuptoken para um Snapshot restaurável. |


### x bwh backup list

Obter a lista de backups automáticos.


- **Utilização**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Copia o backup identificado pelo Backuptoken para um Snapshot restaurável.


- **Utilização**:

```sh
x bwh backup copytosnapshot
```