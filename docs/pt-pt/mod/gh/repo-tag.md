---
url: /pt-pt/mod/gh/repo-tag.md
---
# x gh repo tag

gestão de tags do repositório

## Exemplos

Criar uma tag v0.0.1 para o &lt;commit_sha&gt; do repositório remoto &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | Listar a lista de tags do repositório |
| [x gh repo tag info](#x-gh-repo-tag-info) | Mostrar os detalhes da tag |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | Mostrar a informação de referência da tag |
| [x gh repo tag create](#x-gh-repo-tag-create) | Criar tag do repositório |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | Remover tag do repositório |


### x gh repo tag ls

Listar a lista de tags do repositório


- **Utilização**:

```sh
x gh repo tag ls
```

### x gh repo tag info

Mostrar os detalhes da tag


- **Utilização**:

```sh
x gh repo tag info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da tag, por exemplo (v0.0.1), ou .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

Mostrar a informação de referência da tag


- **Utilização**:

```sh
x gh repo tag ref <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da tag, por exemplo (v0.0.1) |


### x gh repo tag create

Criar tag do repositório



::: tip
`--object` é normalmente criado com o último commit do branch especificado, e o &lt;commit_sha&gt; do branch pode ser obtido através de `x gh repo branch ...`
:::


- **Exemplos**:

Criar uma tag v0.0.1 com base no &lt;commit_sha&gt; do repositório remoto &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Utilização**:

```sh
x gh repo tag create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da tag, por exemplo (v0.0.1) |


### x gh repo tag rm

Remover tag do repositório


- **Utilização**:

```sh
x gh repo tag rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da tag, por exemplo (v0.0.1) |
