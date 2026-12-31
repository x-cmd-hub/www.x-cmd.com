---
url: /pt-br/mod/webtop/container.md
---
# x webtop container

Gerenciar o contêiner webtop

## Exemplo

Criar um contêiner de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Listar todos os contêineres webtop

```sh
x webtop container ps
```

Entrar no contêiner x-webtop-40000 e abrir uma sessão bash

```sh
x webtop container bash x-webtop-40000
```

Parar o contêiner x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Remover forçadamente todos os contêineres webtop

```sh
x webtop container rmfa
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Remover forçadamente todos os contêineres webtop |
| [x webtop container run](#x-webtop-container-run) | Criar e executar um novo contêiner a partir de uma imagem webtop |
| [x webtop container ps](#x-webtop-container-ps) | Listar todos os contêineres webtop |
| [x webtop container stop](#x-webtop-container-stop) | Parar o contêiner webtop |
| [x webtop container restart](#x-webtop-container-restart) | Reiniciar o contêiner Webtop. |
| [x webtop container start](#x-webtop-container-start) | Iniciar o contêiner Webtop parado. |
| [x webtop container rm](#x-webtop-container-rm) | Remover o contêiner webtop |
| [x webtop container pause](#x-webtop-container-pause) | Pausar todos os processos no contêiner webtop |
| [x webtop container unpause](#x-webtop-container-unpause) | Retomar os processos no contêiner webtop |
| [x webtop container bash](#x-webtop-container-bash) | Entrar no contêiner webtop e abrir uma sessão bash |
| [x webtop container all](#x-webtop-container-all) | Gerencie todos os contêineres webtop com um clique |


### x webtop container rmfa

Remover forçadamente todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Criar e executar um novo contêiner a partir de uma imagem webtop


- **Exemplo**:

Criar um contêiner de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Criar um contêiner ubuntu-kde e definir 007 como sufixo do contêiner

```sh
x webtop container run --name 007 ubuntu-kde
```

Criar um contêiner ubuntu-kde e configurá-lo para usar a porta 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Uso**:

```sh
x webtop container|c run <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem webtop |


### x webtop container ps

Listar todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |


### x webtop container stop

Parar o contêiner webtop


- **Exemplo**:

Parar o contêiner chamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Parar o contêiner com o nome de sufixo 40000

```sh
x webtop container stop 40000
```

Parar o contêiner com o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Parar todos os contêineres webtop

```sh
x webtop container stop --all
```

- **Uso**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Parar todos os contêineres webtop |


### x webtop container stop --all

Parar todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Reiniciar o contêiner Webtop.


- **Exemplo**:

Reiniciar o contêiner chamado x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Reiniciar o contêiner com o nome de sufixo 40000

```sh
x webtop container restart 40000
```

Reiniciar o contêiner com o ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c restart <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


### x webtop container start

Iniciar o contêiner Webtop parado.


- **Exemplo**:

Iniciar o contêiner chamado x-webtop-40000

```sh
x webtop container start x-webtop-40000
```

Iniciar o contêiner com o nome de sufixo 40000

```sh
x webtop container start 40000
```

Iniciar o contêiner com o ID 1c574bbf68f1

```sh
x webtop container start --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c start <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


### x webtop container rm

Remover o contêiner webtop


- **Exemplo**:

Remover o contêiner chamado x-webtop-40000

```sh
x webtop container rm x-webtop-40000
```

Remover o contêiner com o nome de sufixo 40000

```sh
x webtop container rm 40000
```

Remover o contêiner com o ID 1c574bbf68f1

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


### x webtop container pause

Pausar todos os processos no contêiner webtop


- **Exemplo**:

Pausar todos os processos no contêiner x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar os processos dentro do contêiner com o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos os processos nos contêineres webtop

```sh
x webtop container pause --all
```

- **Uso**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | contêiner |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | todos os contêineres webtop |


### x webtop container pause --all

todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Retomar os processos no contêiner webtop


- **Exemplo**:

Retomar todos os processos no contêiner x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Retomar os processos dentro do contêiner com o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Retomar todos os processos nos contêineres webtop

```sh
x webtop container unpause --all
```

- **Uso**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | contêiner |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | todos os contêineres webtop |


### x webtop container unpause --all

todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

Entrar no contêiner webtop e abrir uma sessão bash


- **Exemplo**:

Entrar no contêiner x-webtop-40000 e abrir uma sessão bash

```sh
x webtop container bash x-webtop-40000
```

- **Uso**:

```sh
x webtop container|c bash <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


### x webtop container all

Gerencie todos os contêineres webtop com um clique


- **Exemplo**:

Parar todos os contêineres webtop

```sh
x webtop container all stop
```

Reiniciar todos os contêineres webtop

```sh
x webtop container all restart
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Parar todos os processos nos contêineres webtop |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Retomar todos os processos em cada contêiner webtop |
| [x webtop container all start](#x-webtop-container-all-start) | Iniciar todos os contêineres webtop |
| [x webtop container all restart](#x-webtop-container-all-restart) | Reiniciar todos os contêineres webtop |
| [x webtop container all stop](#x-webtop-container-all-stop) | Parar todos os contêineres webtop |


### x webtop container all pause

Parar todos os processos nos contêineres webtop


- **Uso**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Retomar todos os processos em cada contêiner webtop


- **Uso**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Iniciar todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Reiniciar todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Parar todos os contêineres webtop


- **Uso**:

```sh
x webtop container|c all stop
```