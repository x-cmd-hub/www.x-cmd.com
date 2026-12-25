---
url: /pt-pt/mod/git/part.md
---
# x git part

gestão de repositórios parciais

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Clonar o repositório git de forma esparsa. Incluir apenas todos os ficheiros do nível superior |
| [x git part ls](#x-git-part-ls) | atalho para `git ls-tree`. lista o conteúdo do objeto de árvore |
| [x git part set](#x-git-part-set) | atalho para `x git part checkout set`. Especifica os ficheiros e diretórios para o checkout parcial |
| [x git part add](#x-git-part-add) | atalho para `x git part checkout add`. Adiciona ficheiros ou pastas ao checkout parcial |
| [x git part checkout](#x-git-part-checkout) | gestão do checkout parcial. wrapper de 'git sparse-checkout' |


### x git part cl

Clonar o repositório git de forma esparsa. Incluir apenas todos os ficheiros do nível superior


- **Utilização**:

```sh
x git part cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do repositório remoto |


### x git part ls

atalho para `git ls-tree`. lista o conteúdo do objeto de árvore


- **Utilização**:

```sh
x git part ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | especificar a referência. a predefinição é HEAD |


### x git part set

atalho para `x git part checkout set`. Especifica os ficheiros e diretórios para o checkout parcial


- **Utilização**:

```sh
x git part set <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | ficheiro ou diretório |


### x git part add

atalho para `x git part checkout add`. Adiciona ficheiros ou pastas ao checkout parcial


- **Utilização**:

```sh
x git part add <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | ficheiro ou diretório |


### x git part checkout

gestão do checkout parcial. wrapper de 'git sparse-checkout'


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | Inicializar o checkout parcial |
| [x git part checkout ls](#x-git-part-checkout-ls) | listar ficheiros ou pastas do checkout parcial |
| [x git part checkout set](#x-git-part-checkout-set) | Configurar ficheiros e diretórios do checkout parcial |
| [x git part checkout add](#x-git-part-checkout-add) | Adicionar ficheiros ou pastas ao checkout parcial |
| [x git part checkout disable](#x-git-part-checkout-disable) | Desativar o modo de checkout parcial. Voltar ao modo de repositório completo |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | reaplicar o modo de checkout parcial |


### x git part checkout init

Inicializar o checkout parcial


- **Utilização**:

```sh
x git part checkout|co init
```

### x git part checkout ls

listar ficheiros ou pastas do checkout parcial


- **Utilização**:

```sh
x git part checkout|co ls
```

### x git part checkout set

Configurar ficheiros e diretórios do checkout parcial


- **Utilização**:

```sh
x git part checkout|co set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ficheiro ou diretório. [ por defeito, todos os ficheiros e diretórios ] |


### x git part checkout add

Adicionar ficheiros ou pastas ao checkout parcial


- **Utilização**:

```sh
x git part checkout|co add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ficheiro ou diretório |


### x git part checkout disable

Desativar o modo de checkout parcial. Voltar ao modo de repositório completo


- **Utilização**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

reaplicar o modo de checkout parcial


- **Utilização**:

```sh
x git part checkout|co reapply
```