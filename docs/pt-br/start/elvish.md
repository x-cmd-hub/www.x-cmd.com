---
url: /pt-br/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Visão geral

O Elvish é um shell moderno escrito em Go, indicado para quem quer fazer processamento de dados complexo e operações interativas na linha de comando. O kit de ferramentas x-cmd se integra ao Elvish para aprimorar sua funcionalidade e a experiência de uso.

## Instalando o x-cmd

::::ol
:::li Usando curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Usando wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Ativando uma instalação do x-cmd já existente
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no Elvish:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Possíveis erros de instalação
Durante a instalação, você pode ver este erro:

```sh
sh: Cannot set tty process group (No such process)
```

Isso acontece ao usar `sh -i` com comandos em pipe, porque o `sh -i` não consegue obter um terminal de controle (tty) para interagir. É o comportamento normal do shell e não afeta a instalação nem o funcionamento do x-cmd. Pode ser ignorado com segurança.
:::

## Alterações feitas por `x elv --setup` no rc.elv

Ao rodar `x elv --setup`, as seguintes operações são executadas:

1. Acrescenta os dois módulos [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) e [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) em `$HOME/.config/elvish/lib`
2. Acrescenta uma linha em `$HOME/.config/elvish/rc.elv` para habilitar esses módulos na partida

### Código de ativação

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- A injeção do código é feita pelo [código do módulo elv](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)
- Termina com o comentário de marcação `# boot up x-cmd in Elvish.`
- Finalidade: importar as funções aprimoradas, acrescentar entradas ao PATH
- Estratégia: minimizar a remoção de código do rc.elv para não apagar por engano as configurações do usuário

:::tip Recomendação de configuração
Se você instalar ferramentas pelo x-cmd (como starship, asdf) que precisem de configuração no `rc.elv`, coloque o código de configuração **depois** do código de ativação do x-cmd.
:::

## Perguntas frequentes

:::details Status de suporte {open}
1. **Suporta a instalação via pixi e a ativação automática**

2. **Suporte a aliases com prefixo @**
   - Os aliases que começam com @ são usados principalmente pelos módulos de LLM (como @gpt e @gemini no módulo chat, e @zh e @en no módulo writer)
   - Como o Elvish não suporta aliases com prefixo @, os aliases do módulo writer são oferecidos como `a:en`, `a:zh`
   - Como a abordagem com `a:` já é usada no encapsulamento de módulos, o writer ativa diretamente todos os aliases de idioma (os demais shells ativam com base no idioma do sistema)
   - Atualmente, os aliases não podem ser desativados na partida via `x boot alias disable [chat|writer]` no Elvish

**Nota**: o suporte acima está atualmente em Beta.
:::
