---
url: /pt-br/mod/free/cookbook-2.md
---

# Aprofundamento no modelo de memória do macOS | filosofia de design do x free

## Por que a memória do macOS é tão complexa?

Se você já usou o comando `free` do Linux e depois olhou o `vm_stat` do macOS, talvez tenha ficado confuso — por que as estatísticas de memória do macOS são tão bagunçadas? `wired`, `active`, `inactive`, `speculative`, `throttled`, `purgeable`, `occupied`... esses termos são esmagadores.

**A causa raiz é que o macOS adota mecanismos complexos de compressão de memória e cache em camadas.**

O Linux usa uma estratégia simples de Swap (swap para disco), enquanto o macOS, para equilibrar performance e vida útil do SSD, introduziu o Memory Compressor — comprime páginas de memória inativas e as mantém na memória, em vez de gravá-las direto no disco.

## Ideia central: o modelo de identidades do x-cmd

**Antes de tudo, um aviso: este não é um modelo da documentação oficial do macOS — é um framework original de compreensão de memória criado pela equipe do x-cmd.**

Diante das estatísticas de memória complexas do macOS, desenvolvemos uma **identidade concisa**:

```
app + purgeable + cache = active + inactive + spec
```

O significado profundo dessa equação:
- **Camada Detail (esquerda)**: entender a memória pela **finalidade** — dados de aplicativos, cache descartável, cache de arquivos
- **Camada vm_stat (direita)**: entender a memória pelo **estado** — páginas ativas, páginas inativas, páginas especulativas

**Por que essa identidade é importante?**

Ela estabelece um **mapeamento matemático** entre as duas perspectivas. O usuário pode entender "para que está sendo usada a minha memória" na camada Detail (aplicativo, cache, recuperável), sabendo a quais estados físicos da camada vm_stat isso corresponde.

**O valor desse modelo**:
- **Evita sobrecarga de informação**: simplifica de 10+ campos do vm_stat para 6 conceitos
- **Retém o essencial**: qual memória é dado do usuário, qual é recuperável, qual é reservada pelo sistema
- **Verificabilidade**: apesar de haver 1-2% de erro estatístico, a identidade basicamente se mantém, o que prova que o modelo é confiável

## Camada Detail e camada vm_stat: representação dupla da memória

O design central do `x free` é a **visão de duas camadas**:

```
Detail layer (conceptual view): wired  compressed  app  purgeable  cache  available
                                      ↓         ↓      ↓        ↓       ↓         ↓
vm_stat layer (raw counters): wired   occupied    -        -       -   spec+throt+free
```

### Camada Detail: visão conceitual orientada ao usuário

Esta camada responde **"para que está sendo usada a memória"**:

| Campo | Significado | Metáfora de UI |
|-------|---------|-------------|
| **wired** | Memória reservada pelo kernel (Pages wired down) | 🔴 **Vermelho** - Totalmente travada, não pode ser recuperada |
| **compressed** | Dados comprimidos | 🔴 **Vermelho** - Ocupada, e mesmo comprimida continua travada |
| **app** | Conjunto de trabalho dos aplicativos | 🔴 **Vermelho** - Memória de aplicativo em uso ativo |
| **purgeable** | Cache descartável | 🟢 **Verde** + **Sublinhado** - Marcador de recuperabilidade |
| **cache** | Cache de arquivos | 🟢 **Verde** + **Sublinhado** - Marcador de recuperabilidade |
| **available** | Alocável imediatamente | 🟢 **Verde** - Verdadeiramente "livre" |

**Significado da codificação por cor:**
- 🔴 **Vermelho = Atualmente ocupado**: memória em uso pelo sistema ou pelos aplicativos
- 🟢 **Verde = Livre ou provavelmente recuperável**: `purgeable`, `cache`, `available` e o `free/spec/throt` da camada vm_stat
- **Sublinhado = Relação de soma**: `purgeable + cache + app = active + inactive`

**Observação sobre a cor do app:**
Teoricamente, parte da memória de app (inativa) pode ser comprimida ou ir para swap, mas não conseguimos distinguir com precisão o app active/inactive (erros de estimativa podem não bater com o total). Por uma estimativa conservadora, o `app` é marcado em vermelho e **não é contado no `reusable`**. Só o `purgeable` e o `cache`, claramente recuperáveis, são contados como reutilizáveis.

### Camada vm_stat: visão dos contadores brutos

Esta camada mostra os **contadores brutos do comando vm_stat**:

| Campo | Páginas correspondentes | Descrição |
|-------|---------------------|-------------|
| **wired** | Pages wired down | Igual à camada Detail |
| **compressed** | Pages occupied by compressor | Páginas físicas ocupadas pelo compressor |
| **active** | Pages active | Páginas anônimas ativas recentemente |
| **inactive** | Pages inactive | Páginas inativas mas não comprimidas |
| **free** | Pages free | Completamente livres |
| **spec** | Pages speculative | Páginas pré-alocadas |
| **throt** | Pages throttled | Páginas estranguladas (limites de apps em segundo plano) |

### Referência dos campos da camada Detail

| Campo | Cálculo | Descrição detalhada |
|-------|-------------|----------------------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **Memória reservada pelo hardware**. Usada permanentemente pelo firmware, GPU, EFI etc. O SO não consegue gerenciar nem usar. Em Macs de 128GiB, normalmente ~1.8-1.9 GiB ficam reservados |
| **wired** | `Pages wired down` | **Memória reservada pelo kernel**. Inclui código do kernel, drivers, estruturas críticas e memória travada via `mlock()`. **Não pode ir para swap nem ser comprimida**. Sob pressão de memória, é a única parte totalmente não recuperável |
| **compressed** | `Pages occupied by compressor` | **Tamanho dos dados comprimidos**. Páginas físicas ocupadas pelo compressor de memória. Continua ocupada apesar da compressão e não pode ser usada para outros fins |
| **app** | `Anonymous pages - Pages purgeable` | **Conjunto de trabalho dos aplicativos**. Memória anônima realmente usada pelos apps (excluindo a descartável). Marcada em vermelho porque a parte recuperável não pode ser distinguida com precisão |
| **purgeable** | `Pages purgeable` | **Cache recuperável**. Memória marcada pelo app que pode ser descartada ou ir para swap sob pressão. Contada como memória recuperável |
| **cache** | `File-backed pages` | **Cache de arquivos**. Páginas de memória mapeadas de arquivos, podem ser recuperadas. Contada como memória recuperável |
| **available** | `Pages free + Pages throttled` | **Alocável imediatamente**. Memória de verdade livre (excluindo a especulativa). Memória que o sistema consegue alocar na hora para novas requisições |

**Por que o `purgeable/cache` da camada Detail não tem contrapartes diretas na camada vm_stat?**

Porque eles estão espalhados em `active/inactive` — a memória descartável do macOS é um **marcador**, não um tipo de página independente. O `vm_stat` enxerga estados físicos de página, enquanto o `purgeable` é um atributo lógico.

## Identidades: expressão matemática da consistência dos dados

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (Detail layer sum = vm_stat layer sum)
```

A última linha é o significado profundo dos sublinhados no `x free`: **estabelecer o mapeamento entre a camada Detail e a camada vm_stat por meio de alinhamento visual e identidade matemática**.

## Filosofia de design: por que esses conceitos?

### 1. Posicionamento: a camada do meio

O `x free` se posiciona assim: **mais profissional que a GUI (Monitor de Atividade), mais fácil que o vm_stat**.

| Ferramenta | Características | Problema |
|------|-----------------|---------|
| Monitor de Atividade | Simplificado demais (só App/Wired/Compressed/Used) | Informação insuficiente, não dá para entender a alocação de memória |
| vm_stat | Baixo nível demais (contagens brutas de páginas) | Difícil de entender, conceitos abstratos |
| **x free** | Ponto médio — profissional e compreensível | ✅ Equilíbrio entre profissionalismo e legibilidade |

### 2. Nomenclatura ancorada no vm_stat

Princípio de nomenclatura: **usar diretamente a terminologia do vm_stat, sem introduzir conceitos novos desnecessários**.

| Campo do x free | Origem | Por que não criar termos novos? |
|--------------|--------|---------------------------|
| `wired` | `Pages wired down` | Uso direto, o usuário pode conferir no vm_stat |
| `compressed` | `Pages occupied by compressor` | Uso direto, claro e explícito |
| `free` | `Pages free` | Uso direto, consistente com o sistema |
| `spec` | `Pages speculative` | Abreviatura, mas reconhecível |

**Termos deliberadamente evitados**:
- Nenhum conceito de `buff/cache` ou `shared` do Linux (evita confusão entre plataformas)
- Nenhum sistema de terminologia novo, desconectado do vm_stat (mantém a comparabilidade)

### 3. A camada Detail introduz apenas conceitos intutivos e limitados

Com base no vm_stat, introduzimos só 3 conceitos novos:

| Conceito novo | Significado | Motivo da introdução |
|-------------|---------|-------------------------|
| **reusable** | Memória recuperável (purgeable + cache + available) | Evita confusão entre o `free` do vm_stat e o `available` da camada Detail |
| **app** | Conjunto de trabalho dos aplicativos (Anonymous - purgeable) | Mais intuitivo que `anonymous`, evita o conceito `anon` do Linux |
| **cache** | Cache de arquivos (File-backed pages) | Intuitivo, parecido com o do Linux mas com implementação diferente |

**Por que não introduzir mais conceitos?**
- Cada conceito novo adiciona carga cognitiva
- O objetivo é achar o equilíbrio entre "compreensão completa" e "compreensão fácil"

### 4. O valor das identidades (igualdades aproximadas)

**Pergunta**: Por que aceitar uma diferença de 1-2% em vez de igualdade exata?

**Resposta**:
1. **Realidade física**: o vm_stat não é um retrato atômico, os contadores são coletados em momentos diferentes
2. **Dinâmica do kernel**: o kernel pode estar alocando/recuperando memória durante a coleta
3. **Valor do modelo**: apesar da aproximação, as identidades ajudam o usuário a construir um **modelo conceitual completo de memória**

```
app + purgeable + cache ≈ active + inactive + spec
```

Essa identidade aproximada, com as **pistas visuais de sublinhado**, ajuda o usuário a entender: **a mesma memória física, representações diferentes em diferentes camadas de abstração**.

**Compromissos de design**:
- Precisão vs Compreensibilidade: optamos pela segunda
- Completude vs Simplicidade:e alcança as duas via camadas (Mem/Detail/vm_stat)

### Resumo dos princípios de design

```
┌─────────────────────────────────────────────────────────┐
│  x free — princípios de design                          │
├─────────────────────────────────────────────────────────┤
│  1. Camada do meio: Profissional < x free < baixo nível │
│  2. Âncora de nomes: usar a terminologia do vm_stat     │
│  3. Conceitos limitados: só 3 conceitos novos           │
│  4. Aproximação tem valor: modelo conceitual > precisão │
│  5. Metáfora visual: cor + sublinhado = densidade       │
└─────────────────────────────────────────────────────────┘
```

### Evolução do design: da falha da identidade para a coluna de hardware

**Isto não é um erro — é a história de uma jornada de design.**

Em versões iniciais do `x free`, contávamos com uma identidade central para validar a correção dos dados:
```
app + purgeable + cache = active + inactive
```

Em um **Mac de 32GiB**, essa equação parecia se manter "mais ou menos" — a diferença era de apenas algumas centenas de MiB, dentro da faixa aceitável. Atribuímos isso a diferenças de tempo ou à alocação dinâmica do kernel.

Mas, quando implantamos o código em um **Mac de 128GiB**, o problema ficou inegável:
- Os contadores do `vm_stat` somavam apenas **~126GiB**
- **Faltava 1.9GiB inteiros** (não apenas algumas centenas de MiB!)
- Se fosse erro estatístico, a taxa seria de **1.5%** — totalmente inaceitável

**A investigação**:
1. **Suspeita de erro de cálculo**: conferimos os scripts AWK e confirmamos que não havia overflow nem problemas de arredondamento
2. **Suspeita de omissão do vm_stat**: comparamos o `vm_stat` com o `sysctl hw.memsize` e confirmamos que este realmente é 128GiB
3. **Descoberta-chave**: o `sysctl hw.memsize_usable` retornou **126.1GiB**
4. **A verdade revelada**: `hw.memsize - hw.memsize_usable = 1.9GiB` — exatamente a quantia que faltava

**O que é a memória reservada pelo hardware?**
```
hw.memsize          : 128.0 GiB  (Total hardware memory)
hw.memsize_usable   : 126.1 GiB  (OS usable memory)
hardware reserved   :   1.9 GiB  (Firmware/GPU/EFI usage)
```

**Para onde foi essa memória?**
- **Código do firmware**: regiões reservadas do firmware EFI/UEFI carregadas no boot
- **Mapeamento de memória da GPU**: mapeamento reservado para GPUs integradas ou discretas
- **Gerenciamento do sistema**: Secure Enclave e outras regiões de segurança no Apple Silicon
- **Overhead de alinhamento**: custos de alinhamento para o gerenciamento de memória de páginas grandes

**Por que não era óbvio em máquinas de 32GiB?**
- Máquinas de 32GiB reservam cerca de **0.8GiB** (2.5%)
- Máquinas de 128GiB reservam cerca de **1.9GiB** (1.5%)
- Percentuais semelhantes, mas valores absolutos muito diferentes (0.8 vs 1.9)
- Em 32GiB, 0.8GiB era fácil de descartar como "overhead do kernel"

**Decisão de design: adicionar a coluna de hardware**

Essa descoberta nos levou a adicionar a coluna `hardware` na UI:
- **Cor**: Vermelho escuro — indicando "ocupado permanentemente, o SO não gerencia"
- **Posição**: coluna mais à esquerda — indicando "descontado do total primeiro"
- **Propósito**: explicar por que o `vm_stat` não consegue ver toda a memória

Essa é a filosofia de design do `x free`: **não mascarar a complexidade, mas apresentá-la com clareza**.

## wired: memória especial do kernel

**Natureza especial da memória wired**:

| Tipo | Pode ir para swap | Pode ser comprimido | Descrição |
|------|----------|----------------|-------------|
| **wired** | ❌ **NÃO** | ❌ **NÃO** | **Travada pelo kernel, totalmente não recuperável** |
| compressed | ❌ NÃO | ✅ Já comprimido | Já comprimido na memória |
| app | ⚠️ Parcialmente | ✅ Parcialmente | A parte inativa é recuperável, mas não dá para distinguir com precisão |
| purgeable | ✅ Sim | ✅ Sim | Pode ser liberada a qualquer momento |
| cache | ✅ Sim | ✅ Sim | Cache de arquivos |
| available | N/A | N/A | Já está livre |

**Observação sobre a cor**: o vermelho indica apenas "atualmente ocupado", não totalmente não recuperável. No entanto, o `wired` é de fato o único tipo totalmente não recuperável, enquanto o `app` é marcado em vermelho e não é contado no `reusable` por causa da impossibilidade de estimar com precisão as partes recuperáveis.

## Filosofia de design da UI

O design da interface do `x free` segue o princípio da **"camadas cognitivas"**:

1. **Primeira linha Mem/Swap**: visão geral máxima, respondendo "a memória é suficiente"
2. **Camada Detail**: abstração conceitual, respondendo "para que está sendo usada a memória"
3. **Camada vm_stat**: detalhes brutos, respondendo "como exatamente ela é contada no baixo nível"

**Significado da indentação e das linhas em branco:**
- Indentação de 2 colunas: empurra o conteúdo do início da linha, formando visualmente um bloco de leitura unificado
- Separação por linha em branco: no modo de repetição `-c`, deixa espaços visuais suficientes entre cada saída

**Sublinhado em vez de vídeo reverso:**
- O vídeo reverso é brusco demais e chama a atenção
- O sublinhado dá uma dica gentil de "este é um grupo com relações matemáticas"

## Do vm_stat para o Detail: recodificação da informação

Saída bruta do `vm_stat`:
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

Depois da recodificação do `x free`:
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**O valor da recodificação:**
- De "contagens de páginas" para "unidades legíveis por humanos"
- De "estados brutos" para "finalidades conceituais"
- De "números isolados" para "sistemas codificados por cor"

Essa é a filosofia de design do `x free`: **tornar o modelo de memória complexo do macOS compreensível, inferível e acionável**.
