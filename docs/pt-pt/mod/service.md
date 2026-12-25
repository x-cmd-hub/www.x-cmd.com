---
url: /pt-pt/mod/service.md
---
# x service

Gere os serviços do sistema, incluindo iniciar, parar, reiniciar e consultar o estado.

Permite ver os logs do serviço, verificar se está ativo e pausar ou retomar serviços.


::: tip O nome do serviço pode incluir ou não o sufixo .service.
Usa o subcomando log para ver a saída do registo do serviço em tempo real.
:::


## Exemplos

Exemplo: iniciar o serviço nginx

```sh
x service start nginx
```

Exemplo: parar o serviço nginx

```sh
x service stop nginx
```

Exemplo: reiniciar o serviço nginx

```sh
x service restart nginx
```

Exemplo: verificar o estado do serviço nginx

```sh
x service status nginx
```

Exemplo: ver os logs do serviço nginx

```sh
x service log nginx
```

Exemplo: verificar se o serviço nginx está ativo

```sh
x service isalive nginx
```

Exemplo: pausar o serviço nginx

```sh
x service pause nginx
```

Exemplo: retomar o serviço nginx

```sh
x service resume nginx
```

Exemplo: registar myservice para arranque automático

```sh
x service install myservice
```

Exemplo: remover myservice do arranque automático

```sh
x service uninstall myservice
```

## Utilização

```sh
x service [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do serviço |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x service start](/pt-pt/mod/service/start.md) | Iniciar o serviço especificado |
| [x service stop](/pt-pt/mod/service/stop.md) | Parar o serviço especificado |
| [x service restart](/pt-pt/mod/service/restart.md) | Reiniciar o serviço especificado |
| [x service status](/pt-pt/mod/service/status.md) | Apresentar o estado do serviço |
| [x service log](/pt-pt/mod/service/log.md) | Apresentar os logs do serviço |
| [x service isalive](/pt-pt/mod/service/isalive.md) | Verificar se o serviço está ativo |
| [x service pause](/pt-pt/mod/service/pause.md) | Pausar o serviço |
| [x service resume](/pt-pt/mod/service/resume.md) | Retomar o serviço pausado |
| [x service rm](/pt-pt/mod/service/rm.md) | Remover o serviço |
| [x service install](/pt-pt/mod/service/install.md) | Registar o serviço para arranque automático (gera um plist launchd ou uma unidade systemd) |
| [x service uninstall](/pt-pt/mod/service/uninstall.md) | Remover o serviço do arranque automático |
