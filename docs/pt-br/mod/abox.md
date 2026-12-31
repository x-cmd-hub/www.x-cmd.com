---
url: /pt-br/mod/abox.md
---
# x abox

abox é uma ferramenta de linha de comando para gerenciar contêineres Docker de agentes de IA.

Ela permite iniciar, parar e reiniciar contêineres rapidamente,

bem como interagir com eles via tmux, ssh, exec etc.

Adequado para desenvolvimento local e testes de agentes de programação de IA (por ex. Claude Code, Codex, OpenCode).


::: tip Início rápido:
1. Iniciar o contêiner: `x abox start`
2. Conectar ao contêiner e abrir a sessão tmux chamada claude: `x abox tmux :claude`
3. Parar o contêiner: `x abox stop`
:::


## Exemplo

Iniciar o contêiner padrão (sem SSH)

```sh
x abox start
```

Iniciar o contêiner com SSH (senha aleatória)

```sh
x abox start --pass - --port 2222
```

Iniciar um contêiner nomeado com chave SSH

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Remover o contêiner padrão

```sh
x abox rm
```

Listar todos os contêineres abox

```sh
x abox ls
```

Conectar ao contêiner padrão via tmux

```sh
x abox t
```

Iniciar uma sessão tmux chamada 'claude' no contêiner

```sh
x abox tmux :claude
```

Parar o contêiner padrão

```sh
x abox stop
```

Pausar o contêiner padrão

```sh
x abox pause
```

Retomar o contêiner padrão

```sh
x abox resume
```

Iniciar um bash interativo no contêiner padrão

```sh
x abox cmdi bash
```

Limpar todos os contêineres e imagens abox

```sh
x abox clearall
```

Garantir que a imagem abox exista (reconstruí-la automaticamente se estiver ausente)

```sh
x abox prepare
```

Forçar a reconstrução da imagem abox (sem cache)

```sh
x abox rebuild
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x abox start](/pt-br/mod/abox/start.md) | Iniciar um novo contêiner abox |
| [x abox stop](/pt-br/mod/abox/stop.md) | Parar o contêiner abox especificado |
| [x abox restart](/pt-br/mod/abox/restart.md) | Reiniciar o contêiner abox especificado |
| [x abox pause](/pt-br/mod/abox/pause.md) | Pausar o contêiner abox especificado |
| [x abox resume](/pt-br/mod/abox/resume.md) | Retomar o contêiner abox especificado |
| [x abox rm](/pt-br/mod/abox/rm.md) | Remover o contêiner abox especificado |
| [x abox ls](/pt-br/mod/abox/ls.md) | Listar todos os contêineres abox |
| [x abox fz](/pt-br/mod/abox/fz.md) | Selecionar contêineres abox interativamente usando FZF |
| [x abox tmux](/pt-br/mod/abox/tmux.md) | Conectar ao contêiner via tmux |
| [x abox cmd](/pt-br/mod/abox/cmd.md) | Executar um comando no contêiner (não interativo) |
| [x abox cmdi](/pt-br/mod/abox/cmdi.md) | Executar um comando no contêiner (interativo) |
| [x abox login](/pt-br/mod/abox/login.md) | Entrar no contêiner (iniciar o bash) |
| [x abox clearall](/pt-br/mod/abox/clearall.md) | Parar e remover todos os contêineres e imagens abox |
| [x abox prepare](/pt-br/mod/abox/prepare.md) | Garantir que a imagem abox exista e reconstruí-la se estiver ausente |
| [x abox rebuild](/pt-br/mod/abox/rebuild.md) | Reconstruir a imagem abox a partir da base ubuntu ignorando o cache |
