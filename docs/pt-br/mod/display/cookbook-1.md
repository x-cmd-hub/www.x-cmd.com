---
url: /pt-br/mod/display/cookbook-1.md
---

# Vários monitores te confundem? O x display organiza tudo em uma tabela

Com vários monitores conectados, descobrir qual é qual, qual a resolução e por qual porta ele está conectado exige vasculhar as configurações do sistema — clicando por aí sem fim. Depurar problemas de exibição é ainda pior — o macOS não tem comando direto para conferir o brilho em tempo real de cada tela.

O `x display` organiza tudo isso em uma única tabela.

## Início rápido

```bash
x display          # info detalhada + tabela compacta
```

![x display](/pt-br/image/mod/display.1_1.webp)

Dois modos para alternar:

- **`x display`**: informação detalhada e tabela compacta juntas, o mais completo
- **`x display ls`**: só a tabela compacta — resolução, taxa de atualização, tipo de conexão, marcador de monitor principal
- **`x display stat`**: brilho em tempo real de cada tela

## Perguntas frequentes (FAQ)

### Q: Por que o info mostra uma resolução diferente da que eu vejo?

Monitores Retina do macOS têm dois conceitos: "resolução lógica" e "resolução física em pixels". As Configurações do Sistema mostram a resolução lógica (por exemplo, 2560x1440), enquanto o `x display info` mostra também a resolução em pixels (por exemplo, 5120x2880). As duas têm uma relação de 2x — não é erro do monitor.

### Q: Faltou o brilho de alguma tela no stat?

O `x display stat` obtém o brilho pela API CoreDisplay (macOS) ou pelo xrandr (Linux). Alguns monitores externos não suportam consulta de brilho (especialmente os modelos HDMI mais antigos), então o valor de brilho aparece ausente nessas telas. Veja a seção "DDC/CI e controle de brilho" acima para mais detalhes.

### Q: Quais tipos de conexão existem?

O `x display` mostra o tipo de conexão do monitor. Os tipos mais comuns são: **HDMI**, **USB-C / DisplayPort** (USB-C Alt Mode), **Thunderbolt**. O tipo exato depende da conexão real entre o monitor e o cabo, obtido via `system_profiler` no macOS.

### Q: O monitor novo não aparece no ls depois do hot-plug?

Os dados de exibição ficam em cache. Depois do hot-plug, use a flag `--fresh` para forçar a atualização:

```bash
x display ls --fresh       # re-detectar todos os monitores
```
