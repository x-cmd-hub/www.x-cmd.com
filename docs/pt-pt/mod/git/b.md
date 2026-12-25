---
url: /pt-pt/mod/git/b.md
---
# x git b

Gestor de branches melhorado

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | Listar branches |
| [x git b mv](#x-git-b-mv) | Mudar o nome do branch |
| [x git b cp](#x-git-b-cp) | Copiar branch |
| [x git b rm](#x-git-b-rm) | Remover branch |
| [x git b desc](#x-git-b-desc) | Mostrar a descrição do branch |
| [x git b map](#x-git-b-map) | Selecionar uma ação coletiva de branch |


### x git b ls

Listar branches


- **Utilização**:

```sh
x git b|branch ls
```

### x git b mv

Mudar o nome do branch


- **Utilização**:

```sh
x git b|branch mv <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch antigo |
| `#2` | nome do novo branch |


### x git b cp

Copiar branch


- **Utilização**:

```sh
x git b|branch cp <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch de base |
| `#2` | nome do novo branch |


### x git b rm

Remover branch


- **Utilização**:

```sh
x git b|branch rm <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | nome do branch |


### x git b desc

Mostrar a descrição do branch


- **Utilização**:

```sh
x git b|branch desc <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |


### x git b map

Selecionar uma ação coletiva de branch


- **Utilização**:

```sh
x git b|branch map <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do remoto |
| `#2` | código da ação |
