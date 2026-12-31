---
url: /pt-br/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## Visão geral

O fish (Friendly Interactive Shell) é um shell de linha de comando inteligente e amigável. O kit de ferramentas x-cmd se integra ao fish para trazer mais prazer e eficiência à sua jornada na linha de comando.

## Instalando o x-cmd

::::ol
:::li Instalação em uma linha
Instale usando curl ou wget:

```bash
curl https://get.x-cmd.com | sh
```

ou

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Carregamento automático na partida
Configure o fish para carregar o x-cmd automaticamente na partida:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Se o comando x já estiver disponível no shell atual (como o bash), você pode usar:

```bash
x fish --setup
```
:::
::::

:::info Dicas
- Não tem o fish instalado? O `x fish` baixa e inicia a versão estável mais recente para você
- O `x fish` prefere usar o fish instalado no sistema; se não o encontrar, baixa automaticamente
:::

## Customização de temas

Embora o [módulo theme](/pt-br/mod/theme.md) do x-cmd só suporte shells POSIX, você pode usar os temas do ohmyposh e do starship através do x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

O x-cmd oferece os módulos dedicados [starship](/pt-br/mod/starship.md) e [ohmyposh](/pt-br/mod/ohmyposh.md), com instalação, configuração e pré-visualização de temas automáticas.

:::info Observações importantes
- Depois de definir um tema, o fish o carrega automaticamente ao iniciar com o x-cmd, sem precisar de configuração manual
- O ohmyposh tem suporte limitado a versões do fish abaixo da 3.3. É recomendável atualizar para a 3.3 ou superior, ou usar o starship
:::

## Completamentos inteligentes

Depois de iniciar o x-cmd, os recursos de completion de comandos do fish são ativados automaticamente.

## Como funciona `x fish --setup`

Por padrão, o fish carrega o arquivo `$HOME/.config/fish/config.fish`. O `x fish --setup` acrescenta isto no início:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

Ele também inicializa o arquivo `$HOME/.x-cmd.root/local/data/fish/rc.fish`. O código-fonte está disponível no [repositório do x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish).

## `x fish`: executando scripts Fish

Mesmo sem o fish pré-instalado, você pode usar o `x fish` para baixar e executar scripts fish:

```bash
x fish                  # shell fish interativo

x hi.fish               # executa hi.fish no diretório atual
x fish hi.fish          # comando equivalente

x ljh:hi.fish           # executa o script compartilhado pelo autor ljh no hub do x-cmd
x fish ljh:hi.fish      # comando equivalente
```

Para mais informações sobre o [serviço hub do x-cmd](https://hub.x-cmd.com), veja a [documentação do módulo hub](/pt-br/mod/hub.md).

## Usando o x-cmd em scripts Fish

### x-cmd já instalado

Se o x-cmd já estiver instalado no ambiente, use o `x fish` para executar scripts:

```fish
# suportado a partir da v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish

# Agora você pode usar os comandos x no script
```

**Observações:**
- Diferente dos demais shells, o fish carrega o `config.fish` por padrão ao executar scripts (modo não interativo)
- Use a flag `--no-config` ou `-N` para impedir o carregamento

### Instalando o x-cmd sob demanda

Instale o x-cmd sob demanda em scripts fish (garanta que o curl ou o wget esteja instalado):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# suportado a partir da v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish
# Agora você pode usar os comandos x no script
```

Se você tiver alguma dúvida, fique à vontade para [enviar seu feedback](/pt-br/start/community.md) no [repositório do x-cmd](https://github.com/x-cmd/x-cmd).
