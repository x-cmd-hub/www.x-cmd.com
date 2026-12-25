---
url: /pt-pt/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, um wrapper para o sandbox-exec do macOS; os utilizadores já podem usar `-0|-1|-3|-5|-9` para definir permissões básicas e adicionar/remover permissões.

## Exemplos

Abrir o claudecode e negar acesso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

O conjunto de regras 9 permite todas as permissões por defeito. Para impedir que o curl aceda à Internet, precisas de especificar --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

O conjunto de regras 0 nega todas as permissões por defeito. Para executar um comando como /bin/echo, precisas de especificar --init e permissão de execução para o ficheiro /bin/echo

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

O conjunto de regras 1 fornece permissões predefinidas para aceder a pastas bin do sistema e executar comandos básicos como echo

```sh
x mac sb -1 /bin/echo hi
```

O conjunto de regras 3 fornece permissões predefinidas para executar ferramentas de linha de comandos não interativas como ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

O conjunto de regras 3 fornece permissões predefinidas para executar ferramentas de linha de comandos não interativas como ls, mas o utilizador ainda precisa de conceder permissão ao diretório de destino

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

O conjunto de regras 5 fornece permissões predefinidas para executar aplicações CLI interativas como bash

```sh
x mac sb -5 bash
```

O conjunto de regras 5 fornece permissões predefinidas para executar aplicações de terminal como `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Negar acesso de escrita a /tmp. O comando `touch /tmp/test.txt` deve falhar.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Permitir acesso de leitura a um ficheiro específico `/etc/hosts`. O comando `cat /etc/hosts` deve ter sucesso.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Negar todo o acesso ao sistema de ficheiros de `/tmp`. O comando `ls /tmp` deve falhar.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Utilização

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Permitir acesso ao diretório de trabalho especificado |
| `--wf`, `--workfile` |  | Permitir acesso ao ficheiro de trabalho especificado |
| `--trace` |  | Imprimir informações de depuração no ficheiro especificado |
| `-c`, `--code` |  | Adicionar código de regra de sandbox personalizado |
| `-q` |  | Adicionar rapidamente código de regra de sandbox (forma curta) |
| `-a` |  | Permitir operações num ficheiro ou caminho. Formato: `[rwx]:caminho`. `r` ler, `w` escrever, `x` executar. `p` ficheiro ou subdiretório (predefinição). Por exemplo: `r:/caminho/para/arquivo` (ler ficheiro), `w:/caminho/para/diretorio` (escrever no diretório), `x:/bin/bash` (executar), `d:/tmp` (diretório e subdiretórios), `f:/etc/hosts` (ficheiro específico) |
| `-d` |  | Negar operações num ficheiro ou caminho. Mesmo formato que -a |
| `-F` |  | Negar acesso ao sistema de ficheiros do caminho especificado (x-denyfs) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--dryrun` | Apenas imprimir o perfil de sandbox gerado, não executar o comando |
| `--pp`, `--print-policy` | Imprimir a política de sandbox gerada |
| `-9` | Permitir todas as operações por defeito (allow default); os utilizadores podem reduzir as permissões para evitar erros acidentais ou proteger contra a fuga de informações privadas; assim é possível montar uma sandbox segura com uma abordagem de lista negra |
| `-1` | Usar o conjunto de regras 1 (x-ruleset-1), que permite aceder a pastas bin do sistema e executar comandos básicos |
| `-3` | Usar o conjunto de regras 3 (x-ruleset-3), que permite executar ferramentas de linha de comandos não interativas |
| `-5` | Usar o conjunto de regras 5 (x-ruleset-5), que permite executar aplicações CLI interativas |
| `-8` | Usar o conjunto de regras 8 (x-ruleset-8), que permite aceder à área de transferência |
| `--init` | Permitir operações de inicialização (x-init) |
| `--all` | Permitir todo o acesso ao sistema de ficheiros (x-allow-rwx "/") |
| `--allrx` | Permitir permissões de leitura e execução (x-allow-allrx) |
| `--tty` | Permitir acesso ao TTY (x-allow-tty) |
| `--no-tty` | Negar acesso ao TTY (x-deny-tty) |
| `--homebin` | Permitir acesso ao diretório bin do home do utilizador |
| `--sysbin` | Permitir acesso ao diretório bin do sistema |
| `--home` | Permitir acesso ao diretório home do utilizador |
| `--no-home` | Negar acesso ao diretório home do utilizador |
| `--pwd` | Permitir acesso ao diretório de trabalho atual |
| `--no-pwd` | Negar acesso ao diretório de trabalho atual |
| `--ws` | Permitir acesso ao diretório de trabalho (o diretório mais recente com .x-cmd) |
| `--no-ws` | Negar acesso ao diretório de trabalho (o diretório mais recente com .x-cmd) |
| `--fork` | Permitir bifurcação de processos (x-allow-fork) |
| `--no-fork` | Negar bifurcação de processos (x-deny-fork) |
| `--net` | Permitir acesso à rede (x-allow-net) |
| `--no-net` | Negar acesso à rede (x-deny-net) |
| `--e` | Permitir verificação de existência de ficheiros (x-allow-file-existence-check) |
| `--no-e` | Negar verificação de existência de ficheiros (x-deny-file-existence-check) |
| `--ioctl` | Permitir operações de ioctl (x-allow-ioctl) |
| `--no-ioctl` | Negar operações de ioctl (x-deny-ioctl) |
| `--pb` | Permitir acesso à área de transferência (x-allow-pb) |
| `--no-pb` | Negar acesso à área de transferência (x-deny-pb) |
| `--root` | Permitir acesso ao sistema de ficheiros raiz (x-allow-rwx "/") |
| `--no-root` | Negar acesso ao sistema de ficheiros raiz (x-denyfs "/") |
