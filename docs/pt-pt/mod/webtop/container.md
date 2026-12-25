---
url: /pt-pt/mod/webtop/container.md
---
# x webtop container

Gerir o contentor webtop

## Exemplos

Criar um contentor de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Listar todos os contentores webtop

```sh
x webtop container ps
```

Entrar no contentor x-webtop-40000 e abrir uma sessão bash

```sh
x webtop container bash x-webtop-40000
```

Parar o contentor x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Remover à força todos os contentores webtop

```sh
x webtop container rmfa
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Remover à força todos os contentores webtop |
| [x webtop container run](#x-webtop-container-run) | Criar e executar um novo contentor a partir de uma imagem webtop |
| [x webtop container ps](#x-webtop-container-ps) | Listar todos os contentores webtop |
| [x webtop container stop](#x-webtop-container-stop) | Parar o contentor webtop |
| [x webtop container restart](#x-webtop-container-restart) | Reiniciar o contentor Webtop. |
| [x webtop container start](#x-webtop-container-start) | Iniciar o contentor Webtop parado. |
| [x webtop container rm](#x-webtop-container-rm) | Remover o contentor webtop |
| [x webtop container pause](#x-webtop-container-pause) | Pausar todos os processos no contentor webtop |
| [x webtop container unpause](#x-webtop-container-unpause) | Retomar os processos no contentor webtop |
| [x webtop container bash](#x-webtop-container-bash) | Entrar no contentor webtop e abrir uma sessão bash |
| [x webtop container all](#x-webtop-container-all) | Gere todos os contentores webtop com um clique |


### x webtop container rmfa

Remover à força todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Criar e executar um novo contentor a partir de uma imagem webtop


- **Exemplos**:

Criar um contentor de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Criar um contentor ubuntu-kde e definir 007 como sufixo do contentor

```sh
x webtop container run --name 007 ubuntu-kde
```

Criar um contentor ubuntu-kde e configurá-lo para usar a porta 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Utilização**:

```sh
x webtop container|c run <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem webtop |


### x webtop container ps

Listar todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |


### x webtop container stop

Parar o contentor webtop


- **Exemplos**:

Parar o contentor chamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Parar o contentor com o nome de sufixo 40000

```sh
x webtop container stop 40000
```

Parar o contentor com o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Parar todos os contentores webtop

```sh
x webtop container stop --all
```

- **Utilização**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Parar todos os contentores webtop |


### x webtop container stop --all

Parar todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Reiniciar o contentor Webtop.


- **Exemplos**:

Reiniciar o contentor chamado x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Reiniciar o contentor com o nome de sufixo 40000

```sh
x webtop container restart 40000
```

Reiniciar o contentor com o ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Utilização**:

```sh
x webtop container|c restart <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


### x webtop container start

Iniciar o contentor Webtop parado.


- **Exemplos**:

Iniciar o contentor chamado x-webtop-40000

```sh
x webtop container start x-webtop-40000
```

Iniciar o contentor com o nome de sufixo 40000

```sh
x webtop container start 40000
```

Iniciar o contentor com o ID 1c574bbf68f1

```sh
x webtop container start --id 1c574bbf68f1
```

- **Utilização**:

```sh
x webtop container|c start <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


### x webtop container rm

Remover o contentor webtop


- **Exemplos**:

Remover o contentor chamado x-webtop-40000

```sh
x webtop container rm x-webtop-40000
```

Remover o contentor com o nome de sufixo 40000

```sh
x webtop container rm 40000
```

Remover o contentor com o ID 1c574bbf68f1

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Utilização**:

```sh
x webtop container|c rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


### x webtop container pause

Pausar todos os processos no contentor webtop


- **Exemplos**:

Pausar todos os processos no contentor x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar os processos dentro do contentor com o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos os processos nos contentores webtop

```sh
x webtop container pause --all
```

- **Utilização**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | contentor |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | todos os contentores webtop |


### x webtop container pause --all

todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Retomar os processos no contentor webtop


- **Exemplos**:

Retomar todos os processos no contentor x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Retomar os processos dentro do contentor com o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Retomar todos os processos nos contentores webtop

```sh
x webtop container unpause --all
```

- **Utilização**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | contentor |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | todos os contentores webtop |


### x webtop container unpause --all

todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

Entrar no contentor webtop e abrir uma sessão bash


- **Exemplos**:

Entrar no contentor x-webtop-40000 e abrir uma sessão bash

```sh
x webtop container bash x-webtop-40000
```

- **Utilização**:

```sh
x webtop container|c bash <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


### x webtop container all

Gere todos os contentores webtop com um clique


- **Exemplos**:

Parar todos os contentores webtop

```sh
x webtop container all stop
```

Reiniciar todos os contentores webtop

```sh
x webtop container all restart
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Parar todos os processos nos contentores webtop |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Retomar todos os processos em cada contentor webtop |
| [x webtop container all start](#x-webtop-container-all-start) | Iniciar todos os contentores webtop |
| [x webtop container all restart](#x-webtop-container-all-restart) | Reiniciar todos os contentores webtop |
| [x webtop container all stop](#x-webtop-container-all-stop) | Parar todos os contentores webtop |


### x webtop container all pause

Parar todos os processos nos contentores webtop


- **Utilização**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Retomar todos os processos em cada contentor webtop


- **Utilização**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Iniciar todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Reiniciar todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Parar todos os contentores webtop


- **Utilização**:

```sh
x webtop container|c all stop
```