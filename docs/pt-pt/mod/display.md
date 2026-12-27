---
url: /pt-pt/mod/display.md
---
# x display

Ferramenta de exibição com quatro modos:
- "x display" (padrão = sum): informações detalhadas de exibição + tabela compacta de monitores
- "x display info": propriedades detalhadas do monitor no formato key:value

  (nome, tipo, resolução, taxa de atualização, conexão, número de série, ID de produto/fabricante)
- "x display ls": tabela compacta (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": status de exibição em tempo real (brilho)

Multiplataforma (macOS/Linux/Windows) com suporte a cores TTY.

Fontes de dados:

  macOS — system_profiler SPDisplaysDataType (texto + JSON)

  Linux — xrandr (com fallback para /sys/class/drm)

  Windows — wmic Win32_DesktopMonitor

## Exemplos

Exemplo: Exibir uma visão geral completa (tabela info + ls)

```sh
x display
```

Exemplo: Exibir apenas os detalhes do monitor

```sh
x display info
```

Exemplo: Forçar a atualização do cache e obter novamente as informações de exibição

```sh
x display info --fresh
```

Exemplo: Listar os monitores em uma tabela compacta

```sh
x display ls
```

Exemplo: Exibir o status do brilho em tempo real

```sh
x display stat
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x display sum](/pt-pt/mod/display/sum.md) | Exibir uma visão geral completa (equivalente a x display). |
| [x display info](/pt-pt/mod/display/info.md) | Exibir as propriedades detalhadas do monitor no formato key:value. |
| [x display ls](/pt-pt/mod/display/ls.md) | Exibir a tabela compacta de monitores. |
| [x display stat](/pt-pt/mod/display/stat.md) | Exibir o status de exibição em tempo real. |
