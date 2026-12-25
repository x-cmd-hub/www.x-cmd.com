---
url: /pt-pt/mod/advise/man.md
---
# x advise man

Gerir os ficheiros advise jso do x-cmd/advise e bash/zsh-completion

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Mostrar a lista de comandos com preenchimento automático suportados pelo x-cmd/advise e completion atuais |
| [x advise man update](#x-advise-man-update) | Verificar atualizações do pacote x-cmd/advise e completion |
| [x advise man rm](#x-advise-man-rm) | Remover os ficheiros de preenchimento automático especificados em x-cmd/advise ou bash/zsh-completion |
| [x advise man which](#x-advise-man-which) | Devolve o caminho do ficheiro de preenchimento automático especificado em x-cmd/advise ou bash/zsh-completion |
| [x advise man load](#x-advise-man-load) | Carregar o preenchimento automático de comandos com x-cmd/advise ou bash/zsh-completion |


### x advise man ls

Mostrar a lista de comandos com preenchimento automático suportados pelo x-cmd/advise e completion atuais



::: warning
Se BASH_VERSION for inferior a 4.2, não é possível usar bash-completion
:::


- **Utilização**:

```sh
x advise man ls
```

### x advise man update

Verificar atualizações do pacote x-cmd/advise e completion


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | A atualização forçada descarrega o pacote x-cmd/advise |
| [x advise man update completion](#x-advise-man-update-completion) | A atualização forçada descarrega o pacote bash/zsh-completion |
| [x advise man update all](#x-advise-man-update-all) | A atualização forçada descarrega os pacotes x-cmd/advise e bash/zsh-completion |


### x advise man update x-cmd

A atualização forçada descarrega o pacote x-cmd/advise


- **Utilização**:

```sh
x advise man update x-cmd
```

### x advise man update completion

A atualização forçada descarrega o pacote bash/zsh-completion


- **Utilização**:

```sh
x advise man update completion
```

### x advise man update all

A atualização forçada descarrega os pacotes x-cmd/advise e bash/zsh-completion


- **Utilização**:

```sh
x advise man update all
```

### x advise man rm

Remover os ficheiros de preenchimento automático especificados em x-cmd/advise ou bash/zsh-completion


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Remover o ficheiro de preenchimento automático especificado em x-cmd/advise |
| [x advise man rm completion](#x-advise-man-rm-completion) | Remover o ficheiro de preenchimento automático especificado em bash/zsh-completion |


### x advise man rm x-cmd

Remover o ficheiro de preenchimento automático especificado em x-cmd/advise


- **Utilização**:

```sh
x advise man rm x-cmd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ficheiro de preenchimento automático do x-cmd/advise |


### x advise man rm completion

Remover o ficheiro de preenchimento automático especificado em bash/zsh-completion


- **Utilização**:

```sh
x advise man rm completion <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ficheiro de preenchimento automático do bash/zsh-completion |


### x advise man which

Devolve o caminho do ficheiro de preenchimento automático especificado em x-cmd/advise ou bash/zsh-completion



::: warning
Se BASH_VERSION for inferior a 4.2, não é possível usar bash-completion
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Devolve o caminho do ficheiro de preenchimento automático especificado em x-cmd/advise |
| [x advise man which completion](#x-advise-man-which-completion) | Devolve o caminho do ficheiro de preenchimento automático especificado em bash/zsh-completion |


### x advise man which x-cmd

Devolve o caminho do ficheiro de preenchimento automático especificado em x-cmd/advise



::: tip
Usa `x advise man ls x-cmd` para veres que comandos advise têm preenchimento automático
:::


- **Utilização**:

```sh
x advise man which x-cmd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ficheiro de preenchimento automático do x-cmd/advise |


### x advise man which completion

Devolve o caminho do ficheiro de preenchimento automático especificado em bash/zsh-completion



::: tip
Usa `x advise man ls completion` para veres que comandos bash/zsh-completion têm preenchimento automático
:::


- **Utilização**:

```sh
x advise man which completion <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ficheiro de preenchimento automático do bash/zsh-completion |


### x advise man load

Carregar o preenchimento automático de comandos com x-cmd/advise ou bash/zsh-completion



::: warning
Se BASH_VERSION for inferior a 4.2, não é possível usar bash-completion
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Carregar o preenchimento automático de comandos com x-cmd/advise |
| [x advise man load completion](#x-advise-man-load-completion) | Carregar o preenchimento automático de comandos com bash/zsh-completion |
| [x advise man load all](#x-advise-man-load-all) | Carregar o preenchimento automático de comandos com x-cmd/advise e bash/zsh-completion |


### x advise man load x-cmd

Carregar o preenchimento automático de comandos com x-cmd/advise


- **Utilização**:

```sh
x advise man load x-cmd <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Ficheiro de preenchimento automático do x-cmd/advise |


### x advise man load completion

Carregar o preenchimento automático de comandos com bash/zsh-completion


- **Utilização**:

```sh
x advise man load completion
```

### x advise man load all

Carregar o preenchimento automático de comandos com x-cmd/advise e bash/zsh-completion


- **Utilização**:

```sh
x advise man load all
```