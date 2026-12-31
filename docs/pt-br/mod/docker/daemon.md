---
url: /pt-br/mod/docker/daemon.md
---
# x docker daemon

Gerencia o daemon do Docker, permitindo configurar proxies, fontes de registro e reinicializações.


::: info
Este comando modifica o arquivo /etc/docker/daemon.json para configurar o daemon do Docker, por isso usa o módulo sudo para ser executado.
:::


## Exemplo

Definir o espelho do Docker como "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Ver o espelho configurado

```sh
x docker daemon mirror info
```

Definir o proxy do daemon como 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Desdefinir o proxy do daemon

```sh
x docker daemon proxy unset
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | Este módulo modifica a fonte do registro editando o arquivo `/etc/docker/daemon.json`; é preciso reiniciar para que as alterações tenham efeito. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | Gerenciar a configuração de proxy do daemon docker |
| [x docker daemon restart](#x-docker-daemon-restart) | Reiniciar o daemon Docker é uma operação de alto risco; todos os contêineres em execução ou pausados serão encerrados. |


### x docker daemon mirror

Este módulo modifica a fonte do registro editando o arquivo `/etc/docker/daemon.json`; é preciso reiniciar para que as alterações tenham efeito.


- **Exemplo**:

Definir o espelho do docker como "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Remover o espelho

```sh
x docker daemon mirror unset
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | Definir o espelho |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | Remover o espelho |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | Ver o espelho configurado |


### x docker daemon mirror set

Definir o espelho


- **Exemplo**:

Definir o espelho do docker como "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Uso**:

```sh
x docker daemon|d mirror set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do espelho |


### x docker daemon mirror unset

Remover o espelho


- **Uso**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

Ver o espelho configurado


- **Uso**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

Gerenciar a configuração de proxy do daemon docker


- **Exemplo**:

Definir o proxy do daemon como 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Remover o proxy do daemon

```sh
x docker daemon proxy unset
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | Definir o proxy do daemon |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | Remover o proxy do daemon |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | Ver a configuração de proxy do daemon |


### x docker daemon proxy set

Definir o proxy do daemon


- **Exemplo**:

Definir o proxy do daemon como 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Uso**:

```sh
x docker daemon|d proxy set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do proxy |


### x docker daemon proxy unset

Remover o proxy do daemon


- **Uso**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

Ver a configuração de proxy do daemon


- **Uso**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Reiniciar o daemon Docker é uma operação de alto risco; todos os contêineres em execução ou pausados serão encerrados.


- **Uso**:

```sh
x docker daemon|d restart
```