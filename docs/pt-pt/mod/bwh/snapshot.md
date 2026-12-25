---
url: /pt-pt/mod/bwh/snapshot.md
---
# x bwh snapshot

Gere os snapshots do teu VPS.

## Exemplos

Lista todos os snapshots disponíveis para o VPS atual.

```sh
x bwh snapshot list
```

Cria um novo snapshot com a descrição fornecida.

```sh
x bwh snapshot create <description>
```

Elimina o snapshot especificado.

```sh
x bwh snapshot delete <fileName>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Criar um snapshot. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Obter a lista de snapshots. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Eliminar o snapshot pelo nome do ficheiro. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Restaurar o snapshot pelo nome do ficheiro. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Definir ou remover o atributo sticky. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Desativa a capacidade de definir ou remover propriedades sticky |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Gera um token com o qual o snapshot pode ser transferido para outra instância. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Importa um snapshot de outra instância identificada por VEID e Token. |


### x bwh snapshot create

Criar um snapshot.


- **Utilização**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Obter a lista de snapshots.


- **Utilização**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Eliminar o snapshot pelo nome do ficheiro.


- **Utilização**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Restaurar o snapshot pelo nome do ficheiro.


- **Utilização**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Definir ou remover o atributo sticky.


- **Utilização**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Desativa a capacidade de definir ou remover propriedades sticky


- **Utilização**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Gera um token com o qual o snapshot pode ser transferido para outra instância.


- **Utilização**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Importa um snapshot de outra instância identificada por VEID e Token.


- **Utilização**:

```sh
x bwh snapshot import
```