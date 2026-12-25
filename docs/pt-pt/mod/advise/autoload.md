---
url: /pt-pt/mod/advise/autoload.md
---
# x advise autoload

Gerir o modo de carregamento automático do preenchimento de comandos do x-cmd


::: tip auto: Carregamento automático (predefinição). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados, para evitar que o preenchimento do x-cmd os substitua.
all: Carrega todo o preenchimento automático, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion.

x: Carrega apenas o preenchimento dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion.

never: Desativa todas as funcionalidades de preenchimento de comandos do x-cmd.
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Obter o modo de carregamento automático atual (predefinição auto) |
| [x advise autoload set](#x-advise-autoload-set) | Definir o modo de carregamento automático atual |


### x advise autoload get

Obter o modo de carregamento automático atual (predefinição auto)


- **Utilização**:

```sh
x advise autoload get
```

### x advise autoload set

Definir o modo de carregamento automático atual


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Carregamento automático (predefinição). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados para evitar que as conclusões x-cmd os substituam |
| [x advise autoload set all](#x-advise-autoload-set-all) | Carrega todas as conclusões, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion |
| [x advise autoload set x](#x-advise-autoload-set-x) | Carrega apenas as conclusões dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion |
| [x advise autoload set never](#x-advise-autoload-set-never) | Desativa todas as funcionalidades de conclusão de comandos do x-cmd |


### x advise autoload set auto

Carregamento automático (predefinição). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados para evitar que as conclusões x-cmd os substituam


- **Utilização**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Carrega todas as conclusões, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion


- **Utilização**:

```sh
x advise autoload set all
```

### x advise autoload set x

Carrega apenas as conclusões dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion


- **Utilização**:

```sh
x advise autoload set x
```

### x advise autoload set never

Desativa todas as funcionalidades de conclusão de comandos do x-cmd


- **Utilização**:

```sh
x advise autoload set never
```