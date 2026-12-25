---
url: /pt-pt/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Visão geral

O Elvish é um shell moderno escrito em Go, indicado para quem quer fazer processamento de dados complexo e operações interativas na linha de comandos. O kit de ferramentas x-cmd integra-se no Elvish para melhorar a sua funcionalidade e a experiência de utilização.

## Instalar o x-cmd

::::ol
:::li Usar o curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Usar o wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Ativar uma instalação do x-cmd já existente
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no Elvish:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Possíveis erros de instalação
Durante a instalação, podes ver este erro:

```sh
sh: Cannot set tty process group (No such process)
```

Isto acontece ao usar `sh -i` com comandos em pipe, porque o `sh -i` não consegue obter um terminal de controlo (tty) para interagir. É o comportamento normal do shell e não afeta a instalação nem o funcionamento do x-cmd. Pode ser ignorado com segurança.
:::

## Alterações feitas por `x elv --setup` no rc.elv

Ao executar `x elv --setup`, o x-cmd faz as seguintes operações:

1. Acrescenta os dois módulos [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) e [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) a `$HOME/.config/elvish/lib`
2. Acrescenta uma linha a `$HOME/.config/elvish/rc.elv` para ativar esses módulos no arranque

### Código de ativação

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- O [código do módulo elv](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57) faz a injeção do código
- Termina com o comentário de marcação `# boot up x-cmd in Elvish.`
- Finalidade: importar as funções melhoradas, acrescentar entradas ao PATH
- Estratégia: minimizar a remoção de código do rc.elv para não apagar sem querer as configurações do utilizador

:::tip Recomendação de configuração
Se instalares ferramentas pelo x-cmd (como starship, asdf) que precisem de configuração no `rc.elv`, coloca o código de configuração **depois** do código de ativação do x-cmd.
:::

## Perguntas frequentes

:::details Status de suporte {open}
1. **Tem suporte à instalação via pixi e à ativação automática**

2. **Suporte a aliases com prefixo @**
   - Os aliases que começam com @ são usados principalmente pelos módulos de LLM (como @gpt e @gemini no módulo chat, e @zh e @en no módulo writer)
   - Como o Elvish não tem suporte a aliases com prefixo @, o módulo writer disponibiliza os aliases como `a:en`, `a:zh`
   - Como a abordagem com `a:` já é usada no encapsulamento de módulos, o writer ativa diretamente todos os aliases de idioma (os demais shells ativam com base no idioma do sistema)
   - Atualmente, os aliases não podem ser desativados no arranque via `x boot alias disable [chat|writer]` no Elvish

**Nota**: o suporte acima está atualmente em Beta.
:::
