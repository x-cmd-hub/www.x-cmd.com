---
url: /pt-pt/mod/free/cookbook-3.md
---

# Modelo de memória do Linux e a interpretação do x free

## A verdade sobre as estatísticas de memória do Linux

O kernel do Linux adota uma estratégia de **cache oportunista**: usar a memória livre para cachear dados de ficheiros sempre que possível; liberar a cache imediatamente quando as aplicações precisam de memória.

O `x free` lê o `/proc/meminfo` para fornecer a visão geral da memória:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## Significado dos campos

| Campo | Origem | Descrição |
|-------|--------|-------------|
| **total** | MemTotal | Memória física total |
| **used** | MemTotal - MemFree | Memória usada (incluindo a cache) |
| **free** | MemFree | Memória completamente livre |
| **shared** | Shmem | Memória partilhada (tmpfs etc.) |
| **buff/cache** | Buffers + Cached | Cache de ficheiros e buffers |
| **available** | MemAvailable | Memória disponível estimada pelo kernel |

**Ideia-chave**: um `used` alto não significa pressão de memória, porque o `buff/cache` pode ser recuperado a qualquer momento.

## Identidades

```
total = used + free
used  = Applications + Kernel data + buff/cache
available ≈ free + buff/cache recuperável
```

O `available` é um valor estimado pelo kernel, normalmente menor que `free + buff/cache`, porque parte da cache são páginas de ficheiro ativas que não podem ser descartadas na hora.

## Diferenças em relação à versão para macOS

A versão para macOS usa a **visão de duas camadas Detail/vm_stat** para lidar com a compressão complexa de memória, enquanto a versão para Linux mantém o **formato predefinido de camada única**:

- O Linux não tem mecanismo de compressão de memória (sem a coluna compressed)
- O `buff/cache` do Linux equivale a `cache + purgeable` do macOS
- O Linux usa o formato predefinido do comando `free`, para facilitar a migração do utilizador

## Codificação por cor

| Elemento | Cor | Significado |
|---------|-------|---------|
| **Rótulo Mem:/Swap:** | Ciano | Identificador de memória |
| **used** | Muda conforme o uso | >80% vermelho, 50-80% amarelo, <50% verde |
| **free/available** | Muda conforme a disponibilidade | Verde para suficiente, vermelho para apertado |
| **buff/cache** | Verde | Cache recuperável |

As cores indicam o nível de pressão de memória, não a recuperabilidade absoluta.

## Quando se preocupar

| Situação | Critério | Sugestão |
|----------|----------|------------|
| 🟢 **Saudável** | `available` > 20% do total | Nenhuma ação necessária |
| 🟡 **Atenção** | `available` < 10% do total | Acompanha as tendências |
| 🔴 **Perigo** | `available` < 5% do total | Fecha aplicações ou adiciona memória |

**Uso de swap**: um uso leve é normal, >80% indica falta de memória severa.
