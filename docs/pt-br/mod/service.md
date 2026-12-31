---
url: /pt-br/mod/service.md
---
# x service

Gerencie os serviços do sistema, incluindo iniciar, parar, reiniciar e consultar o status.

Permite ver os logs do serviço, verificar se está ativo e pausar ou retomar serviços.


::: tip O nome do serviço pode incluir ou não o sufixo .service.
Use o subcomando log para ver a saída do registro do serviço em tempo real.
:::


## Exemplo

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

Exemplo: verificar o status do serviço nginx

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

Exemplo: registrar myservice para início automático

```sh
x service install myservice
```

Exemplo: remover myservice do início automático

```sh
x service uninstall myservice
```

## Uso

```sh
x service [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do serviço |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x service start](/pt-br/mod/service/start.md) | Iniciar o serviço especificado |
| [x service stop](/pt-br/mod/service/stop.md) | Parar o serviço especificado |
| [x service restart](/pt-br/mod/service/restart.md) | Reiniciar o serviço especificado |
| [x service status](/pt-br/mod/service/status.md) | Exibir o status do serviço |
| [x service log](/pt-br/mod/service/log.md) | Exibir os logs do serviço |
| [x service isalive](/pt-br/mod/service/isalive.md) | Verificar se o serviço está ativo |
| [x service pause](/pt-br/mod/service/pause.md) | Pausar o serviço |
| [x service resume](/pt-br/mod/service/resume.md) | Retomar o serviço pausado |
| [x service rm](/pt-br/mod/service/rm.md) | Remover o serviço |
| [x service install](/pt-br/mod/service/install.md) | Registrar o serviço para início automático (gera um plist launchd ou uma unidade systemd) |
| [x service uninstall](/pt-br/mod/service/uninstall.md) | Remover o serviço do início automático |
