---
url: /pt-br/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Gerenciar o serviço em segundo plano do x claw


::: tip As operações de serviço também podem ser invocadas diretamente via x claw start/stop/restart/status/log.
Use install/uninstall para registrar ou remover as entradas de serviço na inicialização.
:::


## Exemplo

Exemplo: iniciar o serviço em segundo plano do claw

```sh
x claw service start
```

Exemplo: registrar o claw como serviço de inicialização

```sh
x claw service install
```

Exemplo: remover o claw dos serviços de inicialização

```sh
x claw service uninstall
```

Exemplo: verificar o status do serviço claw

```sh
x claw service status
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Iniciar o serviço em segundo plano do x claw |
| [x claw service stop](#x-claw-service-stop) | Parar o serviço em segundo plano do x claw |
| [x claw service restart](#x-claw-service-restart) | Reiniciar o serviço em segundo plano do x claw |
| [x claw service status](#x-claw-service-status) | Mostrar o status do serviço x claw |
| [x claw service log](#x-claw-service-log) | Mostrar os logs do serviço x claw |
| [x claw service install](#x-claw-service-install) | Registrar o x claw como serviço de inicialização |
| [x claw service uninstall](#x-claw-service-uninstall) | Remover o x claw dos serviços de inicialização |


### x claw service start

Iniciar o serviço em segundo plano do x claw



::: tip Inicia apenas o daemon x-claw-service; nenhuma plataforma de mensageria é conectada automaticamente.
Após a inicialização, conecte uma plataforma com `x claw connect <im>`, por exemplo:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Se houver conversas de mensageria ativas, o heartbeat do serviço as mantém conectadas.



    Caso contrário, será registrada uma plataforma pronta recomendada.
:::


- **Exemplo**:

Cenário: Iniciar o serviço de segundo plano do claw

```sh
x claw start
```

Cenário: Conectar o WeChat manualmente após iniciar o serviço

```sh
x claw connect weixin
```

Cenário: Conectar manualmente todos os grupos do Feishu após iniciar o serviço

```sh
x claw connect feishu:groups
```

- **Uso**:

```sh
x claw service start
```

### x claw service stop

Parar o serviço em segundo plano do x claw



::: tip
Pare o serviço em segundo plano do X-Claw e o worker de heartbeat. Para desconectar as plataformas IM, use `x claw disconnect`.
:::


- **Exemplo**:

Cenário: Parar completamente o serviço em segundo plano do claw e o worker de heartbeat

```sh
x claw stop
```

- **Uso**:

```sh
x claw service stop
```

### x claw service restart

Reiniciar o serviço em segundo plano do x claw



::: tip Reinicie o daemon x-claw-service e restaure todas as conexões IM ativas.
Se nenhum chat IM estiver ativo, nenhuma plataforma será conectada automaticamente.

Use `x claw connect <im>` / `x claw disconnect <im>` para gerenciar as conexões.
:::


- **Exemplo**:

Cenário: reiniciar o serviço e restaurar as conexões IM ativas

```sh
x claw restart
```

Cenário: reiniciar o gateway após alterações de configuração

```sh
x claw restart
```

- **Uso**:

```sh
x claw service restart
```

### x claw service status

Mostrar o status do serviço x claw



::: tip Por padrão usa um formato de blocos amigável com Overview / Heartbeat / IM Connections / Cron Jobs.
Use `x claw status --yaml` para saída legível por máquina.
:::


- **Exemplo**:

Cenário: Verificar rapidamente se o gateway está em execução e revisar as conexões de mensageria e o status do Agente

```sh
x claw status
```

Cenário: Emitir YAML para análise por script

```sh
x claw status --yaml
```

- **Uso**:

```sh
x claw service status [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yaml` | Emitir YAML legível por máquina (igual ao comportamento legado de x claw status) |


### x claw service log

Mostrar os logs do serviço x claw



::: tip Os logs incluem o processamento de mensagens e os registros de heartbeat de todas as plataformas IM.
Por padrão são mostradas as últimas 50 entradas de log e depois se acompanha a saída ao vivo.

São suportadas entradas de várias linhas (por ex., saída do Agente).

Os logs de depuração `D|claw:` estão ocultados por padrão; use --debug para mostrá-los.

Os registros de heartbeat têm o prefixo [HB] para fácil identificação.
:::


- **Exemplo**:

Cenário: ver as últimas 50 entradas de log em tempo real para diagnosticar problemas recentes de processamento de mensagens ou de heartbeat

```sh
x claw log
```

Cenário: ver os logs dos últimos 30 minutos

```sh
x claw log --since 30m
```

Cenário: ver as últimas 100 entradas de log

```sh
x claw log --last 100
```

Cenário: ver o histórico completo de logs

```sh
x claw log --all
```

Cenário: ver os logs completos, incluindo as informações de depuração do claw

```sh
x claw log --debug
```

- **Uso**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--since` |  | Mostrar os logs desde o momento indicado |
| `--last` |  | Mostrar apenas as últimas N entradas de log de primeiro nível |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--all` | Exibir o histórico completo (por omissão são mostradas as últimas 50 entradas) |
| `--debug` | Mostrar os logs de depuração do módulo claw (ocultados por padrão) |


### x claw service install

Registrar o x claw como serviço de inicialização



::: tip Se o serviço não estiver em execução, ele será iniciado antes do registro.
Após o registro, o claw é iniciado automaticamente na inicialização do sistema.
:::


- **Exemplo**:

Exemplo: registrar o claw como serviço de inicialização

```sh
x claw service install
```

Exemplo: ativar a inicialização automática após a implantação

```sh
x claw service install
```

- **Uso**:

```sh
x claw service install
```

### x claw service uninstall

Remover o x claw dos serviços de inicialização



::: tip
O serviço não será mais iniciado automaticamente na inicialização, mas um serviço em execução não é interrompido.
:::


- **Exemplo**:

Exemplo: remover o claw dos serviços de inicialização

```sh
x claw service uninstall
```

Exemplo: limpar as entradas de inicialização antes de desinstalar

```sh
x claw service uninstall
```

- **Uso**:

```sh
x claw service uninstall
```