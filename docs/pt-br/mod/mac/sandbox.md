---
url: /pt-br/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, um wrapper para o sandbox-exec do macOS; os usuários agora podem usar `-0|-1|-3|-5|-9` para definir permissões básicas e adicionar/remover permissões.

## Exemplo

Abrir o claudecode e negar acesso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

O conjunto de regras 9 permite todas as permissões por padrão. Para impedir que o curl acesse a Internet você precisa especificar --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

O conjunto de regras 0 nega todas as permissões por padrão. Para executar um comando como /bin/echo, você precisa especificar --init e permissão de execução para o arquivo /bin/echo

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

O conjunto de regras 1 fornece permissões padrão para acessar pastas bin do sistema e executar comandos básicos como echo

```sh
x mac sb -1 /bin/echo hi
```

O conjunto de regras 3 fornece permissões padrão para executar ferramentas de linha de comando não interativas como ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

O conjunto de regras 3 fornece permissões padrão para executar ferramentas de linha de comando não interativas como ls, mas o usuário ainda precisa conceder permissão ao diretório de destino

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

O conjunto de regras 5 fornece permissões padrão para executar aplicativos CLI interativos como bash

```sh
x mac sb -5 bash
```

O conjunto de regras 5 fornece permissões padrão para executar aplicativos de terminal como `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Negar acesso de escrita a /tmp. O comando `touch /tmp/test.txt` deve falhar.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Permitir acesso de leitura a um arquivo específico `/etc/hosts`. O comando `cat /etc/hosts` deve ter sucesso.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Negar todo o acesso ao sistema de arquivos de `/tmp`. O comando `ls /tmp` deve falhar.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Uso

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Permitir acesso ao diretório de trabalho especificado |
| `--wf`, `--workfile` |  | Permitir acesso ao arquivo de trabalho especificado |
| `--trace` |  | Imprimir informações de depuração no arquivo especificado |
| `-c`, `--code` |  | Adicionar código de regra de sandbox personalizado |
| `-q` |  | Adicionar rapidamente código de regra de sandbox (forma curta) |
| `-a` |  | Permitir operações em um arquivo ou caminho. Formato: `[rwx]:caminho`. `r` ler, `w` escrever, `x` executar. `p` arquivo ou subdiretório (padrão). Por exemplo: `r:/caminho/para/arquivo` (ler arquivo), `w:/caminho/para/diretorio` (escrever no diretório), `x:/bin/bash` (executar), `d:/tmp` (diretório e subdiretórios), `f:/etc/hosts` (arquivo específico) |
| `-d` |  | Negar operações em um arquivo ou caminho. Mesmo formato que -a |
| `-F` |  | Negar acesso ao sistema de arquivos do caminho especificado (x-denyfs) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--dryrun` | Apenas imprimir o perfil de sandbox gerado, não executar o comando |
| `--pp`, `--print-policy` | Imprimir a política de sandbox gerada |
| `-9` | Permitir todas as operações por padrão (allow default); os usuários podem reduzir as permissões para evitar erros acidentais ou proteger o vazamento de informações privadas; assim é possível montar um sandbox seguro com uma abordagem de lista negra |
| `-1` | Usar o conjunto de regras 1 (x-ruleset-1), que permite acessar pastas bin do sistema e executar comandos básicos |
| `-3` | Usar o conjunto de regras 3 (x-ruleset-3), que permite executar ferramentas de linha de comando não interativas |
| `-5` | Usar o conjunto de regras 5 (x-ruleset-5), que permite executar aplicativos CLI interativos |
| `-8` | Usar o conjunto de regras 8 (x-ruleset-8), que permite acessar a área de transferência |
| `--init` | Permitir operações de inicialização (x-init) |
| `--all` | Permitir todo o acesso ao sistema de arquivos (x-allow-rwx "/") |
| `--allrx` | Permitir permissões de leitura e execução (x-allow-allrx) |
| `--tty` | Permitir acesso ao TTY (x-allow-tty) |
| `--no-tty` | Negar acesso ao TTY (x-deny-tty) |
| `--homebin` | Permitir acesso ao diretório bin do home do usuário |
| `--sysbin` | Permitir acesso ao diretório bin do sistema |
| `--home` | Permitir acesso ao diretório home do usuário |
| `--no-home` | Negar acesso ao diretório home do usuário |
| `--pwd` | Permitir acesso ao diretório de trabalho atual |
| `--no-pwd` | Negar acesso ao diretório de trabalho atual |
| `--ws` | Permitir acesso ao diretório de trabalho (o diretório mais recente com .x-cmd) |
| `--no-ws` | Negar acesso ao diretório de trabalho (o diretório mais recente com .x-cmd) |
| `--fork` | Permitir bifurcação de processos (x-allow-fork) |
| `--no-fork` | Negar bifurcação de processos (x-deny-fork) |
| `--net` | Permitir acesso à rede (x-allow-net) |
| `--no-net` | Negar acesso à rede (x-deny-net) |
| `--e` | Permitir verificação de existência de arquivos (x-allow-file-existence-check) |
| `--no-e` | Negar verificação de existência de arquivos (x-deny-file-existence-check) |
| `--ioctl` | Permitir operações de ioctl (x-allow-ioctl) |
| `--no-ioctl` | Negar operações de ioctl (x-deny-ioctl) |
| `--pb` | Permitir acesso à área de transferência (x-allow-pb) |
| `--no-pb` | Negar acesso à área de transferência (x-deny-pb) |
| `--root` | Permitir acesso ao sistema de arquivos raiz (x-allow-rwx "/") |
| `--no-root` | Negar acesso ao sistema de arquivos raiz (x-denyfs "/") |
