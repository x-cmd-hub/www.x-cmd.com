---
url: /pt-br/mod/git/sy.md
---
# x git sy

ação de sincronização do git

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | sincronizar o rastreamento e conectar o branch remoto |
| [x git sy pull](#x-git-sy-pull) | busca remota sincronizada |
| [x git sy push](#x-git-sy-push) | envio remoto sincronizado |
| [x git sy run](#x-git-sy-run) | sincronizar o repositório remoto |


### x git sy track

sincronizar o rastreamento e conectar o branch remoto


- **Uso**:

```sh
x git sy|sync track <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | branch local |
| `#2` | branch remoto |


### x git sy pull

busca remota sincronizada


- **Uso**:

```sh
x git sy|sync pull <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do remoto |


### x git sy push

envio remoto sincronizado


- **Uso**:

```sh
x git sy|sync push <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome ou url do remoto |


### x git sy run

sincronizar o repositório remoto


- **Uso**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | nome ou url do remoto |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--clean`, `-c` | guarde as alterações não confirmadas no stash, se houver |
