---
url: /pt-pt/mod/root/repoint.md
---
# x root repoint

Gerir para onde o diretório raiz do x-cmd (`___X_CMD_ROOT`) realmente aponta — mudar a pasta de instância raiz para outro local, deixando uma ligação simbólica no local original

## Exemplos

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta

```sh
x root repoint
```

Mudar a pasta de instância raiz para ~/disk2/x-cmd-root; o caminho ___X_CMD_ROOT original permanece como ligação simbólica a apontar para ela

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Desfazer o repoint, movendo a pasta de instância raiz de volta para o caminho predefinido

```sh
x root repoint revoke
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta (o caminho verdadeiro após resolver as ligações simbólicas) |
| [x root repoint apply](#x-root-repoint-apply) | Mover a pasta de instância raiz do x-cmd para o caminho de destino e fazer com que `___X_CMD_ROOT` aponte para ele através de uma ligação simbólica (o caminho de destino não deve existir) |
| [x root repoint revoke](#x-root-repoint-revoke) | Desfazer o repoint — mover a pasta de instância raiz de volta para o caminho predefinido `___X_CMD_ROOT` e remover a ligação simbólica |


### x root repoint current

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta (o caminho verdadeiro após resolver as ligações simbólicas)


- **Utilização**:

```sh
x root repoint current
```

### x root repoint apply

Mover a pasta de instância raiz do x-cmd para o caminho de destino e fazer com que `___X_CMD_ROOT` aponte para ele através de uma ligação simbólica (o caminho de destino não deve existir)


- **Exemplos**:

Caminho da pasta de destino (não deve existir; criada automaticamente durante a deslocação)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Utilização**:

```sh
x root repoint apply <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Mover a pasta de instância raiz para ~/disk2/x-cmd-root; `___X_CMD_ROOT` torna-se uma ligação simbólica a apontar para ela |


### x root repoint revoke

Desfazer o repoint — mover a pasta de instância raiz de volta para o caminho predefinido `___X_CMD_ROOT` e remover a ligação simbólica


- **Exemplos**:

Voltar ao caminho predefinido, restaurando `___X_CMD_ROOT` como uma pasta real

```sh
x root repoint revoke
```

- **Utilização**:

```sh
x root repoint revoke
```