---
url: /pt-pt/mod/gh/repo-label.md
---
# x gh repo label

gestão de etiquetas de issues do repositório

## Exemplos

Listar todas as etiquetas do repositório x-cmd/x-cmd

```sh
x gh repo label ls -r x-cmd/x-cmd
```

Criar uma etiqueta "enhancement" para x-cmd/x-cmd

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

Remover a etiqueta "enhancement" de x-cmd/x-cmd

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | Listar todas as etiquetas do repositório |
| [x gh repo label create](#x-gh-repo-label-create) | Criar uma etiqueta para o repositório |
| [x gh repo label edit](#x-gh-repo-label-edit) | Atualizar uma etiqueta do repositório |
| [x gh repo label rm](#x-gh-repo-label-rm) | Remover uma etiqueta do repositório |


### x gh repo label ls

Listar todas as etiquetas do repositório


- **Utilização**:

```sh
x gh repo label ls
```

### x gh repo label create

Criar uma etiqueta para o repositório


- **Utilização**:

```sh
x gh repo label create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da etiqueta |


### x gh repo label edit

Atualizar uma etiqueta do repositório


- **Utilização**:

```sh
x gh repo label edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da etiqueta |


### x gh repo label rm

Remover uma etiqueta do repositório


- **Utilização**:

```sh
x gh repo label rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da etiqueta |
