---
url: /pt-br/mod/os.md
---
# x os

Exibe informações do sistema operacional como nome, arquitetura, versão,

tempo de atividade, carga média e mais. Também oferece atalhos para módulos

relacionados como hostname, endianness da CPU e path.


::: tip As variantes 'name_', 'arch_', 'uname_' e 'uptime_' retornam valores por meio da
variável x_ para uma escrita de scripts eficiente. As variantes 'getname_' e

'getarch_' ignoram o cache.
:::

::: tip Parâmetros suportados de 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Entre eles, wsl verifica o ambiente WSL (via

WSL_INTEROP), termux o terminal Android Termux, gitbash o ambiente Git Bash

(via MSYSTEM), e os demais correspondem ao nome do sistema operacional

(win abrange CYGWIN/MSYS/MINGW/Windows).
:::


## Exemplo

Exemplo: exibir o nome atual do sistema operacional

```sh
x os name
```

Exemplo: exibir a arquitetura atual

```sh
x os arch
```

Teste: Verificar se o sistema é Linux (retorna 0/1)

```sh
x os is linux
```

Teste: Verificar se está sendo executado em um ambiente WSL

```sh
x os is wsl
```

Exemplo: exibir o tempo de atividade do sistema

```sh
x os uptime
```

Exemplo: exibir a carga média do sistema

```sh
x os loadavg
```

Exemplo: exibir informações de lançamento do sistema operacional

```sh
x os release
```

Exemplo: exibir o nome de host curto (via módulo hostname)

```sh
x os hostname --short
```

Exemplo: exibir a endianness do sistema (via módulo cpu)

```sh
x os endianness
```

Exemplo: listar as variáveis PATH (via módulo path)

```sh
x os path
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x os name](/pt-br/mod/os/name.md) | Exibir o nome atual do sistema operacional |
| [x os name_](/pt-br/mod/os/name_.md) | Retornar o nome do sistema operacional pela variável x_ (com cache, para uso em scripts) |
| [x os getname_](/pt-br/mod/os/getname_.md) | Retornar o nome do sistema operacional pela variável x_ (sem cache, detecção direta) |
| [x os arch](/pt-br/mod/os/arch.md) | Exibir a arquitetura atual do sistema |
| [x os arch_](/pt-br/mod/os/arch_.md) | Retornar a arquitetura pela variável x_ (com cache, para uso em scripts) |
| [x os getarch_](/pt-br/mod/os/getarch_.md) | Retornar a arquitetura pela variável x_ (sem cache, detecção direta) |
| [x os uname](/pt-br/mod/os/uname.md) | Exibir o valor atual de uname |
| [x os uname_](/pt-br/mod/os/uname_.md) | Retornar uname pela variável x_ (com cache, para uso em scripts) |
| [x os is](/pt-br/mod/os/is.md) | Verificar se o sistema corresponde ao tipo especificado, retorna 0 ou 1 |
| [x os lsname](/pt-br/mod/os/lsname.md) | Listar todos os nomes de sistemas operacionais suportados |
| [x os lsarch](/pt-br/mod/os/lsarch.md) | Listar todos os nomes de arquitetura suportados |
| [x os lsuname](/pt-br/mod/os/lsuname.md) | Listar todos os valores de uname suportados |
| [x os release](/pt-br/mod/os/release.md) | Exibir informações detalhadas da versão do sistema |
| [x os rname](/pt-br/mod/os/rname.md) | Exibir o nome da versão do sistema |
| [x os uptime](/pt-br/mod/os/uptime.md) | Exibir o tempo de atividade do sistema em segundos |
| [x os uptime_](/pt-br/mod/os/uptime_.md) | Retornar os segundos de atividade pela variável x_ (com cache, para uso em scripts) |
| [x os loadavg](/pt-br/mod/os/loadavg.md) | Exibir a carga média do sistema (1 min, 5 min, 15 min) |
| [x os hostname](/pt-br/mod/os/hostname.md) | Exibir o nome de host do sistema (atalho para o módulo hostname) |
| [x os path](/pt-br/mod/os/path.md) | Listar as variáveis de ambiente PATH (atalho para o módulo path) |
| [x os cpu](/pt-br/mod/os/cpu.md) | Exibir informações da CPU (atalho para o módulo cpu) |
