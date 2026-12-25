---
url: /pt-pt/mod/neo.md
---
# x neo

Neofetch é uma versão atualizada do screenfetch, em que "neo" significa "new".

O X-CMD interpreta-o como Neo (de The Matrix). O subcomando

predefinido "fetch" oferece funcionalidades semelhantes às do neofetch.



A longo prazo, o neo irá evoluir para um agente de IA que ajuda os utilizadores

a gerir e compreender o seu sistema operativo com base nas informações

do sistema. Em breve iremos disponibilizar o "x neo chat" para assistência

interativa ao sistema operativo.



Atualmente, apresenta o sistema operativo, kernel, tempo de atividade, pacotes,

shell, ambiente de trabalho, gestor de janelas, CPU, GPU,

memória e outras informações do sistema, juntamente com logótipos de distribuições

em arte ASCII. Tem suporte a logótipos em arte ASCII padrão e grandes, vários

modos de apresentação (mini/std/all/llm/ui) e widgets de informação

personalizáveis.


::: tip Usa 'x neo logo ls' para ver todos os logótipos de distribuições suportados
Usa 'x neo logo large &lt;name&gt;' para apresentar arte ASCII grande

Usa 'x neo --cfg' para configurar o comportamento no arranque
:::


## Exemplos

Apresentar informações do sistema com as definições predefinidas

```sh
x neo
```

Apresentar todas as informações de sistema disponíveis

```sh
x neo fetch --all
```

Listar todos os logótipos de distribuições suportados

```sh
x neo logo ls
```

Imprimir o logótipo em arte ASCII do Arch Linux

```sh
x neo logo print arch
```

Imprimir o logótipo grande do Arch Linux

```sh
x neo logo large arch
```

Apresentar informações mínimas do sistema

```sh
x neo fetch --mini
```

Apresentar informações do sistema sem logótipo

```sh
x neo fetch --no-logo
```

Configurar o comportamento no arranque

```sh
x neo --cfg
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x neo fetch](/pt-pt/mod/neo/fetch.md) | Apresentar informações do sistema (comando predefinido) |
| [x neo logo](/pt-pt/mod/neo/logo.md) | Operações de logótipo - imprimir logótipos em arte ASCII |
| [x neo update](/pt-pt/mod/neo/update.md) | Atualizar o módulo neo |
| [x neo boot](/pt-pt/mod/neo/boot.md) | Operações de inicialização para a apresentação no arranque |
| [x neo fastfetch](/pt-pt/mod/neo/fastfetch.md) | Executar o comando fastfetch |
| [x neo --cfg](/pt-pt/mod/neo/--cfg.md) | Configurar as definições do neo (modos de arranque, tmux e ssh) |
