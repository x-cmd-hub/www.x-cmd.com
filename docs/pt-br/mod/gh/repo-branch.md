---
url: /pt-br/mod/gh/repo-branch.md
---
# x gh repo branch

gestão de branches do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | IU interativa mostra os branches do repositório |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | Listar a lista de branches do repositório |
| [x gh repo branch info](#x-gh-repo-branch-info) | Mostrar os detalhes do branch |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | Mostrar a informação de referência do branch |
| [x gh repo branch create](#x-gh-repo-branch-create) | Criar branch do repositório |
| [x gh repo branch default](#x-gh-repo-branch-default) | Configurar o branch padrão do repositório |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | renomear o branch do repositório |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | Remover branch do repositório |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | gestão de branches de proteção do repositório |


### x gh repo branch ls

IU interativa mostra os branches do repositório


- **Exemplo**:

Usando uma IU interativa, listar todas as branches do repositório x-cmd/x-cmd

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

Usando uma IU interativa, listar todas as branches protegidas do repositório x-cmd/x-cmd

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

Listar a lista de branches do repositório


- **Exemplo**:

Listar todas as branches do repositório x-cmd/x-cmd com tabela de terminal

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

Listar todas as branches protegidas do repositório x-cmd/x-cmd com tabela de terminal

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo branch ll
```

### x gh repo branch info

Mostrar os detalhes do branch


- **Exemplo**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x gh repo branch info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch ref

Mostrar a informação de referência do branch


- **Exemplo**:

Mostrar a informação de referência do branch main de x-cmd/x-cmd

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Uso**:

```sh
x gh repo branch ref <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch create

Criar branch do repositório


- **Uso**:

```sh
x gh repo branch create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch default

Configurar o branch padrão do repositório


- **Uso**:

```sh
x gh repo branch default <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch rename

renomear o branch do repositório


- **Uso**:

```sh
x gh repo branch rename <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | novo nome do branch |


### x gh repo branch rm

Remover branch do repositório


- **Uso**:

```sh
x gh repo branch rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch protection

gestão de branches de proteção do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | lista de branches de proteção |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | informação do branch de proteção |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | Configurar o branch de proteção do repositório |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | Remover a estratégia de branch de proteção do repositório |


### x gh repo branch protection ls

lista de branches de proteção


- **Uso**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

informação do branch de proteção


- **Uso**:

```sh
x gh repo branch protection info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch protection set

Configurar o branch de proteção do repositório


- **Uso**:

```sh
x gh repo branch protection set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x gh repo branch protection unset

Remover a estratégia de branch de proteção do repositório


- **Uso**:

```sh
x gh repo branch protection unset <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |
