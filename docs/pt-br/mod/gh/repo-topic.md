---
url: /pt-br/mod/gh/repo-topic.md
---
# x gh repo topic

gestão de tópicos do repositório

## Exemplo

Listar todos os tópicos do repositório x-cmd/x-cmd

```sh
x gh repo topic add -r user/x-cmd bug
```

Adiciona um tópico chamado bug ao repositório x-cmd

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | Listar todos os tópicos do repositório |
| [x gh repo topic add](#x-gh-repo-topic-add) | Adicionar tópicos ao repositório |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | Substituir todos os tópicos do repositório |


### x gh repo topic ls

Listar todos os tópicos do repositório


- **Uso**:

```sh
x gh repo topic ls
```

### x gh repo topic add

Adicionar tópicos ao repositório


- **Uso**:

```sh
x gh repo topic add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Os tópicos a adicionar ao repositório (separados por ,) |


### x gh repo topic replace

Substituir todos os tópicos do repositório


- **Uso**:

```sh
x gh repo topic replace <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Os tópicos com os quais substituir os do repositório (separados por ,) |
