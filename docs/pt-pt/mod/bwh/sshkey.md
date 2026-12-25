---
url: /pt-pt/mod/bwh/sshkey.md
---
# x bwh sshkey

Gere as chaves SSH do teu VPS.

## Exemplos

Obtém e mostra a chave SSH associada ao VPS atual.

```sh
x bwh sshkey get
```

Atualiza a chave SSH do VPS atual.  Fornece a nova chave SSH como argumento.

```sh
x bwh sshkey update <new_sshkey>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Atualizar as chaves SSH por VM no Hypervisor Vault. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Obter as chaves SSH armazenadas no Hypervisor Vault, bem como as armazenadas no Portal de Faturação. |


### x bwh sshkey update

Atualizar as chaves SSH por VM no Hypervisor Vault.


- **Utilização**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Obter as chaves SSH armazenadas no Hypervisor Vault, bem como as armazenadas no Portal de Faturação.


- **Utilização**:

```sh
x bwh sshkey get
```