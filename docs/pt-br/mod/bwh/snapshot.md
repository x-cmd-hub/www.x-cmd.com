---
url: /pt-br/mod/bwh/snapshot.md
---
# x bwh snapshot

Gerencie os snapshots da sua VPS.

## Exemplo

Lista todos os snapshots disponíveis para a VPS atual.

```sh
x bwh snapshot list
```

Cria um novo snapshot com a descrição fornecida.

```sh
x bwh snapshot create <description>
```

Exclui o snapshot especificado.

```sh
x bwh snapshot delete <fileName>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Criar um snapshot. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Obter a lista de snapshots. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Excluir o snapshot pelo nome do arquivo. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Restaurar o snapshot pelo nome do arquivo. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Definir ou remover o atributo sticky. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Desativa a capacidade de definir ou remover propriedades sticky |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Gera um token com o qual o snapshot pode ser transferido para outra instância. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Importa um snapshot de outra instância identificada por VEID e Token. |


### x bwh snapshot create

Criar um snapshot.


- **Uso**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Obter a lista de snapshots.


- **Uso**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Excluir o snapshot pelo nome do arquivo.


- **Uso**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Restaurar o snapshot pelo nome do arquivo.


- **Uso**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Definir ou remover o atributo sticky.


- **Uso**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Desativa a capacidade de definir ou remover propriedades sticky


- **Uso**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Gera um token com o qual o snapshot pode ser transferido para outra instância.


- **Uso**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Importa um snapshot de outra instância identificada por VEID e Token.


- **Uso**:

```sh
x bwh snapshot import
```