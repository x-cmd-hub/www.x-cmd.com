---
url: /pt-br/mod/bwh/sshkey.md
---
# x bwh sshkey

Gerencie as chaves SSH da sua VPS.

## Exemplo

Recupera e exibe a chave SSH associada à VPS atual.

```sh
x bwh sshkey get
```

Atualiza a chave SSH da VPS atual.  Forneça a nova chave SSH como argumento.

```sh
x bwh sshkey update <new_sshkey>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Atualizar as chaves SSH por VM no Hypervisor Vault. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Obter as chaves SSH armazenadas no Hypervisor Vault, bem como as armazenadas no Portal de Cobrança. |


### x bwh sshkey update

Atualizar as chaves SSH por VM no Hypervisor Vault.


- **Uso**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Obter as chaves SSH armazenadas no Hypervisor Vault, bem como as armazenadas no Portal de Cobrança.


- **Uso**:

```sh
x bwh sshkey get
```