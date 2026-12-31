---
url: /pt-br/mod/advise/man.md
---
# x advise man

Gerenciar os arquivos advise jso do x-cmd/advise e bash/zsh-completion

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Mostrar a lista de comandos de conclusão suportados pelo x-cmd/advise e completion atuais |
| [x advise man update](#x-advise-man-update) | Verificar atualizações do pacote x-cmd/advise e completion |
| [x advise man rm](#x-advise-man-rm) | Remover os arquivos de conclusão especificados em x-cmd/advise ou bash/zsh-completion |
| [x advise man which](#x-advise-man-which) | Retorna o caminho do arquivo de conclusão especificado em x-cmd/advise ou bash/zsh-completion |
| [x advise man load](#x-advise-man-load) | Carregar a conclusão de comandos usando x-cmd/advise ou bash/zsh-completion |


### x advise man ls

Mostrar a lista de comandos de conclusão suportados pelo x-cmd/advise e completion atuais



::: warning
Se BASH_VERSION for menor que 4.2, bash-completion não pode ser usado
:::


- **Uso**:

```sh
x advise man ls
```

### x advise man update

Verificar atualizações do pacote x-cmd/advise e completion


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | A atualização forçada baixa o pacote x-cmd/advise |
| [x advise man update completion](#x-advise-man-update-completion) | A atualização forçada baixa o pacote bash/zsh-completion |
| [x advise man update all](#x-advise-man-update-all) | A atualização forçada baixa os pacotes x-cmd/advise e bash/zsh-completion |


### x advise man update x-cmd

A atualização forçada baixa o pacote x-cmd/advise


- **Uso**:

```sh
x advise man update x-cmd
```

### x advise man update completion

A atualização forçada baixa o pacote bash/zsh-completion


- **Uso**:

```sh
x advise man update completion
```

### x advise man update all

A atualização forçada baixa os pacotes x-cmd/advise e bash/zsh-completion


- **Uso**:

```sh
x advise man update all
```

### x advise man rm

Remover os arquivos de conclusão especificados em x-cmd/advise ou bash/zsh-completion


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Remover o arquivo de conclusão especificado em x-cmd/advise |
| [x advise man rm completion](#x-advise-man-rm-completion) | Remover o arquivo de conclusão especificado em bash/zsh-completion |


### x advise man rm x-cmd

Remover o arquivo de conclusão especificado em x-cmd/advise


- **Uso**:

```sh
x advise man rm x-cmd <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Arquivo de conclusão do x-cmd/advise |


### x advise man rm completion

Remover o arquivo de conclusão especificado em bash/zsh-completion


- **Uso**:

```sh
x advise man rm completion <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Arquivo de conclusão do bash/zsh-completion |


### x advise man which

Retorna o caminho do arquivo de conclusão especificado em x-cmd/advise ou bash/zsh-completion



::: warning
Se BASH_VERSION for menor que 4.2, bash-completion não pode ser usado
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Retorna o caminho do arquivo de conclusão especificado em x-cmd/advise |
| [x advise man which completion](#x-advise-man-which-completion) | Retorna o caminho do arquivo de conclusão especificado em bash/zsh-completion |


### x advise man which x-cmd

Retorna o caminho do arquivo de conclusão especificado em x-cmd/advise



::: tip
Use `x advise man ls x-cmd` para ver quais comandos advise têm conclusão
:::


- **Uso**:

```sh
x advise man which x-cmd <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Arquivo de conclusão do x-cmd/advise |


### x advise man which completion

Retorna o caminho do arquivo de conclusão especificado em bash/zsh-completion



::: tip
Use `x advise man ls completion` para ver quais comandos bash/zsh-completion têm conclusão
:::


- **Uso**:

```sh
x advise man which completion <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Arquivo de conclusão do bash/zsh-completion |


### x advise man load

Carregar a conclusão de comandos usando x-cmd/advise ou bash/zsh-completion



::: warning
Se BASH_VERSION for menor que 4.2, bash-completion não pode ser usado
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Carregar a conclusão de comandos usando x-cmd/advise |
| [x advise man load completion](#x-advise-man-load-completion) | Carregar a conclusão de comandos usando bash/zsh-completion |
| [x advise man load all](#x-advise-man-load-all) | Carregar a conclusão de comandos usando x-cmd/advise e bash/zsh-completion |


### x advise man load x-cmd

Carregar a conclusão de comandos usando x-cmd/advise


- **Uso**:

```sh
x advise man load x-cmd <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Arquivo de conclusão do x-cmd/advise |


### x advise man load completion

Carregar a conclusão de comandos usando bash/zsh-completion


- **Uso**:

```sh
x advise man load completion
```

### x advise man load all

Carregar a conclusão de comandos usando x-cmd/advise e bash/zsh-completion


- **Uso**:

```sh
x advise man load all
```