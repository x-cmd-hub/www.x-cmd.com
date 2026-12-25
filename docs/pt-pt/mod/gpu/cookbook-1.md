---
url: /pt-pt/mod/gpu/cookbook-1.md
---

# Conferir a carga da GPU no macOS sem mais ficar a trocar de ecrã

Conferir a carga da GPU no macOS é surpreendentemente difícil — o Relatório do Sistema tem só informações de hardware, e o Monitor de Atividade não mostra a utilização da GPU. Ao executar modelos ou depurar gráficos, muitas vezes tu queres saber se a GPU está realmente a trabalhar, mas não existe um único lugar onde tu vejas as informações de hardware e a carga atual.

O `x gpu` combina as informações de hardware e a carga em tempo real num único comando.

## Início rápido

```bash
x gpu          # info de hardware + carga em tempo real
```

![x gpu](/pt-pt/image/mod/gpu.1_1.webp)

Subcomandos para as diferentes necessidades:

- **`x gpu`**: info de hardware + carga em tempo real numa única visão, o mais completo
- **`x gpu info`**: só informações de hardware — modelo da GPU, contagem de cores, versão do Metal e outros campos estáticos
- **`x gpu stat`**: só carga em tempo real — utilização da GPU e uso de memória

## Perguntas frequentes (FAQ)

### Q: Quais métricas a utilização da GPU inclui?

O `x gpu stat` imprime três dimensões de utilização: **GPU utilization** (carga geral de computação), **Renderer utilization** (carga do pipeline de renderização) e **Tiler utilization** (carga de processamento de vértices). Tu precisas das três para avaliar a atividade da GPU por completo — olhar só uma pode enganar.

### Q: Por que o info mostra informações de display?

O `system_profiler SPDisplaysDataType` do macOS reporta as informações de GPU e de display juntas. O `x gpu info` preserva isso, o que facilita avaliar a capacidade gráfica completa da máquina num único comando — especificações da GPU, capacidades do Metal e displays conectados.

### Q: Como os campos de capacidade do Metal se relacionam com o desempenho real?

`raytracing: True` significa que o hardware tem suporte a aceleração de ray tracing, mas o desempenho real depende do modelo da GPU — o desempenho de ray tracing do M1 é bem inferior à do M3. Esses campos são melhores para **determinar a disponibilidade de recursos** (consegue executar) do que para avaliar o desempenho (quão rápido). Para avaliar o desempenho, usa a utilização em tempo real do `x gpu stat`.

### Q: Por que não consigo ler os dados de utilização de GPUs NVIDIA no Linux?

O `x gpu stat` lê `gpu_busy_percent` e `mem_busy_percent` de `/sys/class/drm/card*/device/` no Linux, sem nenhuma dependência. Só que o driver proprietário da NVIDIA (o módulo de kernel `nvidia`) **não expõe dados completos de utilização pelo subsistema DRM** — o `/sys/class/drm/` pode não ter as entradas correspondentes ou os dados podem vir vazios.

### Q: Qual a diferença entre os dados da GPU integrada e da dedicada em portáteis com duas GPUs?

Os portáteis Linux costumam ter a configuração de GPU integrada (Intel/AMD) + GPU dedicada (NVIDIA). O `x gpu` lista todos os dispositivos de GPU sob `/sys/class/drm/`, mas atenção:

- Os dados de utilização da GPU integrada costumam estar completos e disponíveis
- Os dados de utilização da GPU dedicada dependem do tipo de driver
- Depois de trocar a GPU ativa (por exemplo, usando `prime-run` ou `optimus-manager`), usa `x gpu info --fresh` para forçar a atualização da cache
