---
url: /pt-pt/mod/cpu.md
---
# x cpu

Ferramenta de CPU com três modos:
- "x cpu" (padrão = sum): informações estáticas + carga em tempo real, tudo em uma única visão
- "x cpu info": apenas informações estáticas de hardware (modelo, cache, recursos ARM etc.)
- "x cpu stat": apenas carga de CPU em tempo real (total + uso por núcleo)

Também oferece detecção de endianness. multiplataforma com saída unificada.


::: tip
Em Macs com Apple Silicon (por exemplo M1/M2/M3), os 2 primeiros núcleos (cpu0, cpu1) são núcleos de eficiência (E-cores), enquanto os 8 restantes são núcleos de desempenho (P-cores). Execute `x cpu` ou `x cpu stat` para ver a carga em tempo real por núcleo e o tipo de núcleo.
:::


## Exemplos

Exemplo: exibir uma visão geral completa da CPU (info + stat)

```sh
x cpu
```

Exemplo: mostrar apenas as informações estáticas de hardware da CPU

```sh
x cpu info
```

Exemplo: mostrar informações básicas da CPU

```sh
x cpu info --simple
```

Exemplo: mostrar apenas a carga da CPU em tempo real

```sh
x cpu stat
```

Exemplo: detectar a endianness do sistema

```sh
x cpu endianness
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cpu sum](/pt-pt/mod/cpu/sum.md) | Primeiro mostra todos os campos estáticos do hardware e depois acrescenta as estatísticas de carga da CPU em tempo real (igual a executar "x cpu" sem argumentos) |
| [x cpu info](/pt-pt/mod/cpu/info.md) | Mostrar apenas as informações estáticas de hardware da CPU — sem estatísticas de carga. |
| [x cpu stat](/pt-pt/mod/cpu/stat.md) | Mostrar apenas as estatísticas de carga da CPU em tempo real — sem informações de hardware. |
| [x cpu endianness](/pt-pt/mod/cpu/endianness.md) | Detectar a endianness do sistema (l para little-endian, b para big-endian) |
