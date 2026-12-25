---
url: /pt-pt/mod/os.md
---
# x os

Mostra informações do sistema operativo como nome, arquitetura, versão,

tempo de atividade, carga média e mais. Também oferece atalhos para módulos

relacionados como hostname, endianness da CPU e path.


::: tip As variantes 'name_', 'arch_', 'uname_' e 'uptime_' devolvem valores através da
variável x_ para uma escrita de scripts eficiente. As variantes 'getname_' e

'getarch_' ignoram a cache.
:::

::: tip Parâmetros suportados de 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Entre eles, wsl verifica o ambiente WSL (via

WSL_INTEROP), termux o terminal Android Termux, gitbash o ambiente Git Bash

(via MSYSTEM), e os restantes correspondem ao nome do sistema operativo

(win abrange CYGWIN/MSYS/MINGW/Windows).
:::


## Exemplos

Exemplo: mostrar o nome atual do sistema operativo

```sh
x os name
```

Exemplo: mostrar a arquitetura atual

```sh
x os arch
```

Teste: Verificar se o sistema é Linux (devolve 0/1)

```sh
x os is linux
```

Teste: Verificar se está a ser executado num ambiente WSL

```sh
x os is wsl
```

Exemplo: mostrar o tempo de atividade do sistema

```sh
x os uptime
```

Exemplo: mostrar a carga média do sistema

```sh
x os loadavg
```

Exemplo: mostrar informações de lançamento do sistema operativo

```sh
x os release
```

Exemplo: mostrar o nome de anfitrião curto (via módulo hostname)

```sh
x os hostname --short
```

Exemplo: mostrar a endianness do sistema (via módulo cpu)

```sh
x os endianness
```

Exemplo: listar as variáveis PATH (via módulo path)

```sh
x os path
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x os name](/pt-pt/mod/os/name.md) | Mostrar o nome atual do sistema operativo |
| [x os name_](/pt-pt/mod/os/name_.md) | Devolver o nome do sistema operativo através da variável x_ (com cache, para utilização em scripts) |
| [x os getname_](/pt-pt/mod/os/getname_.md) | Devolver o nome do sistema operativo através da variável x_ (sem cache, deteção direta) |
| [x os arch](/pt-pt/mod/os/arch.md) | Mostrar a arquitetura atual do sistema |
| [x os arch_](/pt-pt/mod/os/arch_.md) | Devolver a arquitetura através da variável x_ (com cache, para utilização em scripts) |
| [x os getarch_](/pt-pt/mod/os/getarch_.md) | Devolver a arquitetura através da variável x_ (sem cache, deteção direta) |
| [x os uname](/pt-pt/mod/os/uname.md) | Mostrar o valor atual de uname |
| [x os uname_](/pt-pt/mod/os/uname_.md) | Devolver uname através da variável x_ (com cache, para utilização em scripts) |
| [x os is](/pt-pt/mod/os/is.md) | Verificar se o sistema corresponde ao tipo especificado, devolve 0 ou 1 |
| [x os lsname](/pt-pt/mod/os/lsname.md) | Listar todos os nomes de sistemas operativos suportados |
| [x os lsarch](/pt-pt/mod/os/lsarch.md) | Listar todos os nomes de arquitetura suportados |
| [x os lsuname](/pt-pt/mod/os/lsuname.md) | Listar todos os valores de uname suportados |
| [x os release](/pt-pt/mod/os/release.md) | Mostrar informações detalhadas da versão do sistema |
| [x os rname](/pt-pt/mod/os/rname.md) | Mostrar o nome da versão do sistema |
| [x os uptime](/pt-pt/mod/os/uptime.md) | Mostrar o tempo de atividade do sistema em segundos |
| [x os uptime_](/pt-pt/mod/os/uptime_.md) | Devolver os segundos de atividade através da variável x_ (com cache, para utilização em scripts) |
| [x os loadavg](/pt-pt/mod/os/loadavg.md) | Mostrar a carga média do sistema (1 min, 5 min, 15 min) |
| [x os hostname](/pt-pt/mod/os/hostname.md) | Mostrar o nome de anfitrião do sistema (atalho para o módulo hostname) |
| [x os path](/pt-pt/mod/os/path.md) | Listar as variáveis de ambiente PATH (atalho para o módulo path) |
| [x os cpu](/pt-pt/mod/os/cpu.md) | Mostrar informações da CPU (atalho para o módulo cpu) |
