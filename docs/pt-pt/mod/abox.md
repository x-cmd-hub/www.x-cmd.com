---
url: /pt-pt/mod/abox.md
---
# x abox

abox é uma ferramenta de linha de comandos para gerir contentores Docker de agentes de IA.

Permite iniciar, parar e reiniciar contentores rapidamente,

bem como interagir com eles via tmux, ssh, exec etc.

Adequado para desenvolvimento local e testes de agentes de programação de IA (por ex. Claude Code, Codex, OpenCode).


::: tip Início rápido:
1. Iniciar o contentor: `x abox start`
2. Ligar ao contentor e abrir a sessão tmux chamada claude: `x abox tmux :claude`
3. Parar o contentor: `x abox stop`
:::


## Exemplos

Iniciar o contentor predefinido (sem SSH)

```sh
x abox start
```

Iniciar o contentor com SSH (palavra-passe aleatória)

```sh
x abox start --pass - --port 2222
```

Iniciar um contentor com nome e chave SSH

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Remover o contentor predefinido

```sh
x abox rm
```

Listar todos os contentores abox

```sh
x abox ls
```

Ligar ao contentor predefinido via tmux

```sh
x abox t
```

Iniciar uma sessão tmux chamada 'claude' no contentor

```sh
x abox tmux :claude
```

Parar o contentor predefinido

```sh
x abox stop
```

Colocar em pausa o contentor predefinido

```sh
x abox pause
```

Retomar o contentor predefinido

```sh
x abox resume
```

Iniciar um bash interativo no contentor predefinido

```sh
x abox cmdi bash
```

Limpar todos os contentores e imagens abox

```sh
x abox clearall
```

Garantir que a imagem abox existe (reconstruí-la automaticamente se estiver em falta)

```sh
x abox prepare
```

Forçar a reconstrução da imagem abox (sem cache)

```sh
x abox rebuild
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x abox start](/pt-pt/mod/abox/start.md) | Iniciar um novo contentor abox |
| [x abox stop](/pt-pt/mod/abox/stop.md) | Parar o contentor abox especificado |
| [x abox restart](/pt-pt/mod/abox/restart.md) | Reiniciar o contentor abox especificado |
| [x abox pause](/pt-pt/mod/abox/pause.md) | Colocar em pausa o contentor abox especificado |
| [x abox resume](/pt-pt/mod/abox/resume.md) | Retomar o contentor abox especificado |
| [x abox rm](/pt-pt/mod/abox/rm.md) | Remover o contentor abox especificado |
| [x abox ls](/pt-pt/mod/abox/ls.md) | Listar todos os contentores abox |
| [x abox fz](/pt-pt/mod/abox/fz.md) | Selecionar contentores abox interativamente com FZF |
| [x abox tmux](/pt-pt/mod/abox/tmux.md) | Ligar ao contentor via tmux |
| [x abox cmd](/pt-pt/mod/abox/cmd.md) | Executar um comando no contentor (não interativo) |
| [x abox cmdi](/pt-pt/mod/abox/cmdi.md) | Executar um comando no contentor (interativo) |
| [x abox login](/pt-pt/mod/abox/login.md) | Entrar no contentor (iniciar o bash) |
| [x abox clearall](/pt-pt/mod/abox/clearall.md) | Parar e remover todos os contentores e imagens abox |
| [x abox prepare](/pt-pt/mod/abox/prepare.md) | Garantir que a imagem abox existe e reconstruí-la se estiver em falta |
| [x abox rebuild](/pt-pt/mod/abox/rebuild.md) | Reconstruir a imagem abox a partir da base ubuntu, ignorando a cache |
