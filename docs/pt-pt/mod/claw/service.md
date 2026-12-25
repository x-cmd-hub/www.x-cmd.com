---
url: /pt-pt/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Gerir o serviço em segundo plano do x claw


::: tip As operações de serviço também podem ser invocadas diretamente via x claw start/stop/restart/status/log.
Usa install/uninstall para registar ou remover as entradas de serviço no arranque.
:::


## Exemplos

Exemplo: iniciar o serviço em segundo plano do claw

```sh
x claw service start
```

Exemplo: registar o claw como serviço de arranque

```sh
x claw service install
```

Exemplo: remover o claw dos serviços de arranque

```sh
x claw service uninstall
```

Exemplo: verificar o estado do serviço claw

```sh
x claw service status
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Iniciar o serviço em segundo plano do x claw |
| [x claw service stop](#x-claw-service-stop) | Parar o serviço em segundo plano do x claw |
| [x claw service restart](#x-claw-service-restart) | Reiniciar o serviço em segundo plano do x claw |
| [x claw service status](#x-claw-service-status) | Mostrar o estado do serviço x claw |
| [x claw service log](#x-claw-service-log) | Mostrar os logs do serviço x claw |
| [x claw service install](#x-claw-service-install) | Registar o x claw como serviço de arranque |
| [x claw service uninstall](#x-claw-service-uninstall) | Remover o x claw dos serviços de arranque |


### x claw service start

Iniciar o serviço em segundo plano do x claw



::: tip Inicia apenas o daemon x-claw-service; nenhuma plataforma de mensagens é conectada automaticamente.
Após o arranque, conecta uma plataforma com `x claw connect <im>`, por exemplo:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Se houver conversas de mensagens ativas, o heartbeat do serviço mantém-nas conectadas.



    Caso contrário, será registada uma plataforma pronta recomendada.
:::


- **Exemplos**:

Cenário: Iniciar o serviço em segundo plano do claw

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

- **Utilização**:

```sh
x claw service start
```

### x claw service stop

Parar o serviço em segundo plano do x claw



::: tip
Para o serviço em segundo plano do X-Claw e o worker de heartbeat. Para desconectar as plataformas IM, usa `x claw disconnect`.
:::


- **Exemplos**:

Cenário: Parar completamente o serviço em segundo plano do claw e o worker de heartbeat

```sh
x claw stop
```

- **Utilização**:

```sh
x claw service stop
```

### x claw service restart

Reiniciar o serviço em segundo plano do x claw



::: tip Reinicia o daemon x-claw-service e restaura todas as ligações IM ativas.
Se nenhuma conversa IM estiver ativa, nenhuma plataforma será conectada automaticamente.

Usa `x claw connect <im>` / `x claw disconnect <im>` para gerir as ligações.
:::


- **Exemplos**:

Cenário: reiniciar o serviço e restaurar as ligações IM ativas

```sh
x claw restart
```

Cenário: reiniciar o gateway após alterações de configuração

```sh
x claw restart
```

- **Utilização**:

```sh
x claw service restart
```

### x claw service status

Mostrar o estado do serviço x claw



::: tip Por defeito, usa um formato de blocos amigável com Overview / Heartbeat / IM Connections / Cron Jobs.
Usa `x claw status --yaml` para uma saída legível por máquina.
:::


- **Exemplos**:

Cenário: Verificar rapidamente se o gateway está em execução e rever as ligações de mensagens e o estado do Agente

```sh
x claw status
```

Cenário: Emitir YAML para análise por script

```sh
x claw status --yaml
```

- **Utilização**:

```sh
x claw service status [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yaml` | Emitir YAML legível por máquina (igual ao comportamento antigo de x claw status) |


### x claw service log

Mostrar os logs do serviço x claw



::: tip Os registos incluem o processamento de mensagens e os registos de batimento cardíaco de todas as plataformas IM.
Por omissão são mostradas as últimas 50 entradas de registo e depois segue-se a saída em direto.

São suportadas entradas de várias linhas (por ex., saída do Agente).

Os registos de depuração `D|claw:` estão ocultados por omissão; usa --debug para os mostrar.

Os registos de batimento cardíaco têm o prefixo [HB] para fácil identificação.
:::


- **Exemplos**:

Cenário: ver as últimas 50 entradas de registo em tempo real para diagnosticar problemas recentes de processamento de mensagens ou de batimento cardíaco

```sh
x claw log
```

Cenário: ver os registos dos últimos 30 minutos

```sh
x claw log --since 30m
```

Cenário: ver as últimas 100 entradas de registo

```sh
x claw log --last 100
```

Cenário: ver o histórico completo de registos

```sh
x claw log --all
```

Cenário: ver os registos completos, incluindo as informações de depuração do claw

```sh
x claw log --debug
```

- **Utilização**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--since` |  | Mostrar os registos desde o momento indicado |
| `--last` |  | Mostrar apenas as últimas N entradas de registo de primeiro nível |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Apresentar o histórico completo (por omissão são mostradas as últimas 50 entradas) |
| `--debug` | Mostrar os registos de depuração do módulo claw (ocultados por omissão) |


### x claw service install

Registar o x claw como serviço de arranque



::: tip Se o serviço não estiver em execução, será iniciado antes do registo.
Após o registo, o claw é iniciado automaticamente no arranque do sistema.
:::


- **Exemplos**:

Exemplo: registar o claw como serviço de arranque

```sh
x claw service install
```

Exemplo: ativar o arranque automático após o deploy

```sh
x claw service install
```

- **Utilização**:

```sh
x claw service install
```

### x claw service uninstall

Remover o x claw dos serviços de arranque



::: tip
O serviço deixará de ser iniciado automaticamente no arranque, mas um serviço em execução não é interrompido.
:::


- **Exemplos**:

Exemplo: remover o claw dos serviços de arranque

```sh
x claw service uninstall
```

Exemplo: limpar as entradas de arranque antes de desinstalar

```sh
x claw service uninstall
```

- **Utilização**:

```sh
x claw service uninstall
```