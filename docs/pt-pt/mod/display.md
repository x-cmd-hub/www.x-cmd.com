---
url: /pt-pt/mod/display.md
---
# x display

Ferramenta de ecrã com quatro modos:
- "x display" (predefinição = sum): informações detalhadas do ecrã + tabela compacta de monitores
- "x display info": propriedades detalhadas do monitor no formato key:value

  (nome, tipo, resolução, taxa de atualização, ligação, número de série, ID de produto/fabricante)
- "x display ls": tabela compacta (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": estado do ecrã em tempo real (brilho)

Multiplataforma (macOS/Linux/Windows) com suporte a cores TTY.

Fontes de dados:

  macOS — system_profiler SPDisplaysDataType (texto + JSON)

  Linux — xrandr (com fallback para /sys/class/drm)

  Windows — wmic Win32_DesktopMonitor

## Exemplos

Exemplo: Apresentar uma visão geral completa (tabela info + ls)

```sh
x display
```

Exemplo: Apresentar apenas os detalhes do monitor

```sh
x display info
```

Exemplo: Forçar a atualização da cache e obter novamente as informações do ecrã

```sh
x display info --fresh
```

Exemplo: Listar os monitores numa tabela compacta

```sh
x display ls
```

Exemplo: Apresentar o estado do brilho em tempo real

```sh
x display stat
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x display sum](/pt-pt/mod/display/sum.md) | Apresentar uma visão geral completa (equivalente a x display). |
| [x display info](/pt-pt/mod/display/info.md) | Apresentar as propriedades detalhadas do monitor no formato key:value. |
| [x display ls](/pt-pt/mod/display/ls.md) | Apresentar a tabela compacta de monitores. |
| [x display stat](/pt-pt/mod/display/stat.md) | Apresentar o estado do ecrã em tempo real. |
