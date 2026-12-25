---
url: /pt-pt/mod/git/sy.md
---
# x git sy

ação de sincronização do git

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x git sy track](#x-git-sy-track) | sincronizar o rastreio e ligar o branch remoto |
| [x git sy pull](#x-git-sy-pull) | obtenção remota sincronizada |
| [x git sy push](#x-git-sy-push) | envio remoto sincronizado |
| [x git sy run](#x-git-sy-run) | sincronizar o repositório remoto |


### x git sy track

sincronizar o rastreio e ligar o branch remoto


- **Utilização**:

```sh
x git sy|sync track <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | branch local |
| `#2` | branch remoto |


### x git sy pull

obtenção remota sincronizada


- **Utilização**:

```sh
x git sy|sync pull <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do remoto |


### x git sy push

envio remoto sincronizado


- **Utilização**:

```sh
x git sy|sync push <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome ou url do remoto |


### x git sy run

sincronizar o repositório remoto


- **Utilização**:

```sh
x git sy|sync run [FLAGS] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | nome ou url do remoto |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--clean`, `-c` | guardar no stash as alterações sem commit, se existirem |
