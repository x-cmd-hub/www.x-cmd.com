---
url: /pt-pt/mod/eget/snap.md
---
# x eget snap

Descarregar e executar instantaneamente sem instalar no PATH; como npx


::: tip
A primeira execução descarrega e guarda em cache localmente; as execuções seguintes não têm qualquer custo de rede.
:::

::: tip
--auto-check-update 1d: verifica automaticamente na GitHub Release se há novas versões após 1 dia. Intervalo mínimo 5m; em caso de falha, o mesmo intervalo de 5m antes de tentar novamente.
:::


## Exemplos

Executar o ripgrep diretamente

```sh
x eget snap BurntSushi/ripgrep --version
```

Pesquisar ficheiros por extensão

```sh
x eget snap sharkdp/fd -e py -e js .
```

Executar fzf dentro do tmux

```sh
x eget snap junegunn/fzf --tmux
```

Verificar atualizações automaticamente todos os dias

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

Executar uma versão específica

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

Forçar a verificação de atualizações

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Utilização

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--auto-check-update` |  | Verificar periodicamente na GitHub Release se há novas versões (por exemplo, 1d, 1h, 5m, mínimo 5m) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--update` | Forçar a verificação de atualizações, ignorar a cache |
| `-t`, `--tag` | Especificar a tag de versão |
| `-s`, `--system` | Especificar a plataforma de destino (por exemplo, linux/amd64) |
| `-q`, `--quiet` | Modo silencioso |
