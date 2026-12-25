---
url: /pt-pt/mod/gpu.md
---
# x gpu

Ferramenta de GPU com três modos (sum/info/stat), multiplataforma com formato de saída unificado


::: tip
Queres uma visão completa? `x gpu` combina info (capacidades de hardware) e stat (carga em direto)
:::

::: tip
A recolher estatísticas num script? `x gpu stat` imprime apenas utilização/memória em direto, pronto para pipes
:::

::: tip
Precisas das capacidades do Metal, monitor e taxa de atualização? `x gpu info` omite a utilização
:::

::: tip
No macOS, info é guardado em cache durante 1 dia; adiciona `--fresh` para voltar a executar system_profiler/ioreg
:::

::: tip
Só queres o básico? `x gpu info --simple` omite os campos extra da API Metal e do IOKit
:::


## Exemplos

Exemplo: Apresentar uma visão geral completa da GPU (info + stat)

```sh
x gpu
```

Exemplo: Apresentar apenas as informações estáticas de hardware da GPU

```sh
x gpu info
```

Exemplo: Apresentar as informações básicas da GPU

```sh
x gpu info --simple
```

Exemplo: Forçar a atualização da cache e obter novamente as informações da GPU

```sh
x gpu info --fresh
```

Exemplo: Apresentar apenas a utilização da GPU em tempo real

```sh
x gpu stat
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gpu sum](/pt-pt/mod/gpu/sum.md) | Combina "x gpu info" e "x gpu stat" numa única saída (igual a executar "x gpu" diretamente) |
| [x gpu info](/pt-pt/mod/gpu/info.md) | Mostrar apenas as informações estáticas de hardware da GPU — sem estatísticas de utilização |
| [x gpu stat](/pt-pt/mod/gpu/stat.md) | Mostrar apenas a utilização da GPU e da memória em tempo real — sem informações de hardware |
