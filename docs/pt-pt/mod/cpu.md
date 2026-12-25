---
url: /pt-pt/mod/cpu.md
---
# x cpu

Ferramenta de CPU com três modos:
- "x cpu" (predefinição = sum): informações estáticas + carga em tempo real, tudo numa única vista
- "x cpu info": apenas informações estáticas de hardware (modelo, cache, recursos ARM, etc.)
- "x cpu stat": apenas a carga do CPU em tempo real (total + utilização por núcleo)

Também oferece deteção de endianness. multiplataforma com saída unificada.


::: tip
Em Macs com Apple Silicon (por exemplo M1/M2/M3), os 2 primeiros núcleos (cpu0, cpu1) são núcleos de eficiência (E-cores), enquanto os 8 restantes são núcleos de desempenho (P-cores). Executa `x cpu` ou `x cpu stat` para ver a carga em tempo real por núcleo e o tipo de núcleo.
:::


## Exemplos

Exemplo: apresentar uma visão geral completa do CPU (info + stat)

```sh
x cpu
```

Exemplo: mostrar apenas as informações estáticas de hardware do CPU

```sh
x cpu info
```

Exemplo: mostrar informações básicas do CPU

```sh
x cpu info --simple
```

Exemplo: mostrar apenas a carga do CPU em tempo real

```sh
x cpu stat
```

Exemplo: detetar a endianness do sistema

```sh
x cpu endianness
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cpu sum](/pt-pt/mod/cpu/sum.md) | Mostra primeiro todos os campos estáticos do hardware e depois acrescenta as estatísticas de carga do CPU em tempo real (igual a executar "x cpu" sem argumentos) |
| [x cpu info](/pt-pt/mod/cpu/info.md) | Mostrar apenas as informações estáticas de hardware do CPU — sem estatísticas de carga. |
| [x cpu stat](/pt-pt/mod/cpu/stat.md) | Mostrar apenas as estatísticas de carga do CPU em tempo real — sem informações de hardware. |
| [x cpu endianness](/pt-pt/mod/cpu/endianness.md) | Detetar a endianness do sistema (l para little-endian, b para big-endian) |
