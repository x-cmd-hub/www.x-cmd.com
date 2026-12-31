---
url: /pt-br/mod/root/repoint.md
---
# x root repoint

Gerenciar para onde o diretório raiz do x-cmd (`___X_CMD_ROOT`) realmente aponta — realocar a pasta de instância raiz para outro local, deixando um link simbólico no local original

## Exemplo

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta

```sh
x root repoint
```

Realocar a pasta de instância raiz para ~/disk2/x-cmd-root; o caminho ___X_CMD_ROOT original permanece como link simbólico apontando para ela

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Desfazer o repoint, movendo a pasta de instância raiz de volta ao caminho padrão

```sh
x root repoint revoke
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta (o caminho verdadeiro após resolver os links simbólicos) |
| [x root repoint apply](#x-root-repoint-apply) | Mover a pasta de instância raiz do x-cmd para o caminho de destino e fazer com que `___X_CMD_ROOT` aponte para ele por meio de um link simbólico (o caminho de destino não deve existir) |
| [x root repoint revoke](#x-root-repoint-revoke) | Desfazer o repoint — mover a pasta de instância raiz de volta para o caminho padrão `___X_CMD_ROOT` e remover o link simbólico |


### x root repoint current

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta (o caminho verdadeiro após resolver os links simbólicos)


- **Uso**:

```sh
x root repoint current
```

### x root repoint apply

Mover a pasta de instância raiz do x-cmd para o caminho de destino e fazer com que `___X_CMD_ROOT` aponte para ele por meio de um link simbólico (o caminho de destino não deve existir)


- **Exemplo**:

Caminho da pasta de destino (não deve existir; criada automaticamente durante a movimentação)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Uso**:

```sh
x root repoint apply <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Mover a pasta de instância raiz para ~/disk2/x-cmd-root; `___X_CMD_ROOT` torna-se um link simbólico apontando para ela |


### x root repoint revoke

Desfazer o repoint — mover a pasta de instância raiz de volta para o caminho padrão `___X_CMD_ROOT` e remover o link simbólico


- **Exemplo**:

Voltar ao caminho padrão, restaurando `___X_CMD_ROOT` como uma pasta real

```sh
x root repoint revoke
```

- **Uso**:

```sh
x root repoint revoke
```