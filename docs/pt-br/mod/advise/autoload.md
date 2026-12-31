---
url: /pt-br/mod/advise/autoload.md
---
# x advise autoload

Gerenciar o modo de carregamento automático da conclusão de comandos do x-cmd


::: tip auto: Carregamento automático (padrão). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados para evitar que as conclusões x-cmd os sobrescrevam.
all: Carrega todas as conclusões, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion.

x: Carrega apenas as conclusões dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion.

never: Desabilita todas as funcionalidades de conclusão de comandos do x-cmd.
:::


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Obter o modo de carregamento automático atual (padrão auto) |
| [x advise autoload set](#x-advise-autoload-set) | Definir o modo de carregamento automático atual |


### x advise autoload get

Obter o modo de carregamento automático atual (padrão auto)


- **Uso**:

```sh
x advise autoload get
```

### x advise autoload set

Definir o modo de carregamento automático atual


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Carregamento automático (padrão). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados para evitar que as conclusões x-cmd os sobrescrevam |
| [x advise autoload set all](#x-advise-autoload-set-all) | Carrega todas as conclusões, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion |
| [x advise autoload set x](#x-advise-autoload-set-x) | Carrega apenas as conclusões dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion |
| [x advise autoload set never](#x-advise-autoload-set-never) | Desabilita todas as funcionalidades de conclusão de comandos do x-cmd |


### x advise autoload set auto

Carregamento automático (padrão). Antes de carregar x-cmd/advise e bash/zsh-completion, verifica se bash/zsh-completion e carapace já estão carregados para evitar que as conclusões x-cmd os sobrescrevam


- **Uso**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Carrega todas as conclusões, incluindo os comandos x-cmd, bem como x-cmd/advise e bash/zsh-completion


- **Uso**:

```sh
x advise autoload set all
```

### x advise autoload set x

Carrega apenas as conclusões dos comandos x-cmd, sem carregar x-cmd/advise nem bash/zsh-completion


- **Uso**:

```sh
x advise autoload set x
```

### x advise autoload set never

Desabilita todas as funcionalidades de conclusão de comandos do x-cmd


- **Uso**:

```sh
x advise autoload set never
```