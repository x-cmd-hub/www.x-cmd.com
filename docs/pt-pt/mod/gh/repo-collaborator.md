---
url: /pt-pt/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

gestão de colaboradores do repositório

## Exemplos

Listar colaboradores do repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

Adicionar &lt;user&gt; como colaborador a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | IU interativa mostra colaboradores do repositório |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | Listar colaboradores do repositório |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | Remover colaborador do repositório |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | gestão de convites do repositório |


### x gh repo collaborator ls

IU interativa mostra colaboradores do repositório


- **Utilização**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

Listar colaboradores do repositório


- **Exemplos**:

Listar os colaboradores dos repositórios do utilizador atual

```sh
x gh repo collaborator ll --repo <repo>
```

Listar e mostrar os colaboradores do repositório da organização &lt;org_path&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Utilização**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

Adicionar colaborador ao repositório


- **Exemplos**:

Adicionar &lt;user&gt; como colaborador a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` | caminho de login do utilizador |


### x gh repo collaborator edit

Editar a função do colaborador do repositório


- **Exemplos**:

Editar &lt;user&gt; como permissão de push do colaborador de &lt;org&gt;/&lt;repo&gt;

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |


### x gh repo collaborator rm

Remover colaborador do repositório


- **Utilização**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` | caminho de login do utilizador |


### x gh repo collaborator invitation

gestão de convites do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | Listar convites do repositório ou do utilizador atual |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | Editar a permissão do convite do repositório |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | Aceitar o convite para o utilizador |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | Recusar o convite para o utilizador |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | Cancelar o convite enviado pelo repositório |


### x gh repo collaborator invitation ls

Listar convites do repositório ou do utilizador atual


- **Utilização**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

Editar a permissão do convite do repositório


- **Utilização**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do convite (obter com `x gh repo collaborator invitation ls`) |


### x gh repo collaborator invitation accept

Aceitar o convite para o utilizador


- **Utilização**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do convite (obter com `x gh repo collaborator invitation ls`) |
| `#n` | ID do convite |


### x gh repo collaborator invitation rm

Recusar o convite para o utilizador


- **Utilização**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do convite (obter com `x gh repo collaborator invitation ls`) |
| `#n` | ID do convite |


### x gh repo collaborator invitation cancel

Cancelar o convite enviado pelo repositório


- **Utilização**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do convite (obter com `x gh repo collaborator invitation ls`) |
| `#n` | ID do convite |
