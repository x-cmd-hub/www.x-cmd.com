---
url: /pt-br/mod/git/part.md
---
# x git part

gerenciamento de repositórios parciais

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Clonar esparsamente o repositório git. Incluir apenas todos os arquivos do nível superior |
| [x git part ls](#x-git-part-ls) | atalho para `git ls-tree`. lista o conteúdo do objeto de árvore |
| [x git part set](#x-git-part-set) | atalho para `x git part checkout set`. Especifique os arquivos e diretórios para o checkout parcial |
| [x git part add](#x-git-part-add) | atalho para `x git part checkout add`. Adiciona arquivos ou pastas ao checkout parcial |
| [x git part checkout](#x-git-part-checkout) | gerenciamento do checkout parcial. wrapper de 'git sparse-checkout' |


### x git part cl

Clonar esparsamente o repositório git. Incluir apenas todos os arquivos do nível superior


- **Uso**:

```sh
x git part cl|clone <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | URL do repositório remoto |


### x git part ls

atalho para `git ls-tree`. lista o conteúdo do objeto de árvore


- **Uso**:

```sh
x git part ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | especificar a referência. o padrão é HEAD |


### x git part set

atalho para `x git part checkout set`. Especifique os arquivos e diretórios para o checkout parcial


- **Uso**:

```sh
x git part set <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | arquivo ou diretório |


### x git part add

atalho para `x git part checkout add`. Adiciona arquivos ou pastas ao checkout parcial


- **Uso**:

```sh
x git part add <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | arquivo ou diretório |


### x git part checkout

gerenciamento do checkout parcial. wrapper de 'git sparse-checkout'


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | Inicializar o checkout parcial |
| [x git part checkout ls](#x-git-part-checkout-ls) | listar arquivos ou pastas do checkout parcial |
| [x git part checkout set](#x-git-part-checkout-set) | Configurar arquivos e diretórios do checkout parcial |
| [x git part checkout add](#x-git-part-checkout-add) | Adicionar arquivos ou pastas ao checkout parcial |
| [x git part checkout disable](#x-git-part-checkout-disable) | Desativar o modo de checkout parcial. Voltar ao modo de repositório completo |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | reaplicar o modo de checkout parcial |


### x git part checkout init

Inicializar o checkout parcial


- **Uso**:

```sh
x git part checkout|co init
```

### x git part checkout ls

listar arquivos ou pastas do checkout parcial


- **Uso**:

```sh
x git part checkout|co ls
```

### x git part checkout set

Configurar arquivos e diretórios do checkout parcial


- **Uso**:

```sh
x git part checkout|co set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do arquivo ou diretório. [ padrão todos os arquivos e diretórios ] |


### x git part checkout add

Adicionar arquivos ou pastas ao checkout parcial


- **Uso**:

```sh
x git part checkout|co add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | arquivo ou diretório |


### x git part checkout disable

Desativar o modo de checkout parcial. Voltar ao modo de repositório completo


- **Uso**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

reaplicar o modo de checkout parcial


- **Uso**:

```sh
x git part checkout|co reapply
```