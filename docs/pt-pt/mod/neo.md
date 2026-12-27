---
url: /pt-pt/mod/neo.md
---
# x neo

Neofetch é uma versão atualizada do screenfetch, onde "neo" significa "new".

O X-CMD o interpreta como Neo (de The Matrix). O subcomando

padrão "fetch" oferece funcionalidades semelhantes às do neofetch.



No longo prazo, o neo evoluirá para um agente de IA que auxilia os usuários

a gerenciar e compreender seu sistema operacional com base nas informações

do sistema. Em breve forneceremos "x neo chat" para assistência

interativa ao sistema operacional.



Atualmente, ele exibe sistema operacional, kernel, tempo de atividade, pacotes,

shell, ambiente de área de trabalho, gerenciador de janelas, CPU, GPU,

memória e outras informações do sistema, junto com logotipos de distribuição

em arte ASCII. Suporta logotipos em arte ASCII padrão e grandes, vários

modos de exibição (mini/std/all/llm/ui) e widgets de informação

personalizáveis.


::: tip Use 'x neo logo ls' para ver todos os logotipos de distribuição suportados
Use 'x neo logo large &lt;name&gt;' para exibir arte ASCII grande

Use 'x neo --cfg' para configurar o comportamento de inicialização
:::


## Exemplos

Exibir informações do sistema com as configurações padrão

```sh
x neo
```

Exibir todas as informações de sistema disponíveis

```sh
x neo fetch --all
```

Listar todos os logotipos de distribuição suportados

```sh
x neo logo ls
```

Imprimir o logotipo em arte ASCII do Arch Linux

```sh
x neo logo print arch
```

Imprimir o logotipo grande do Arch Linux

```sh
x neo logo large arch
```

Exibir informações mínimas do sistema

```sh
x neo fetch --mini
```

Exibir informações do sistema sem logotipo

```sh
x neo fetch --no-logo
```

Configurar o comportamento de inicialização

```sh
x neo --cfg
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x neo fetch](/pt-pt/mod/neo/fetch.md) | Exibir informações do sistema (comando padrão) |
| [x neo logo](/pt-pt/mod/neo/logo.md) | Operações de logotipo - imprimir logotipos em arte ASCII |
| [x neo update](/pt-pt/mod/neo/update.md) | Atualizar o módulo neo |
| [x neo boot](/pt-pt/mod/neo/boot.md) | Operações de inicialização para a exibição na inicialização |
| [x neo fastfetch](/pt-pt/mod/neo/fastfetch.md) | Executar o comando fastfetch |
| [x neo --cfg](/pt-pt/mod/neo/--cfg.md) | Configurar as definições do neo (modos de início, tmux e ssh) |
