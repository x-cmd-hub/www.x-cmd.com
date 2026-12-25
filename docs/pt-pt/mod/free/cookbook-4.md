---
url: /pt-pt/mod/free/cookbook-4.md
---

# Kit de análise de memória do macOS | conjunto completo de ferramentas, do sistema ao processo

Enquanto o `x free` oferece uma visão geral de memória do sistema clara, o x-cmd oferece um conjunto de ferramentas profissionais para uma análise mais profunda e detalhada. Este artigo guia-te na escolha da ferramenta certa para a tua necessidade, da análise no nível do sistema à análise no nível dos processos.

## Matriz de posicionamento das ferramentas

| Ferramenta | Posicionamento | Melhor para | Interativa |
|------|-------------|----------|-------------|
| **x free** | Visão geral do sistema | Entender rápido o estado geral da memória | Não |
| **x btop** | Detalhes de um processo | Examinar o uso de memória de um processo específico | Sim |
| **x btm** | Estatísticas da árvore de processos | Ver a memória de processos pai e filho agrupados | Sim |
| **x ps** | Consulta rápida | Conferir memória de processos direto na linha de comandos | Não |
| **m mem** | Baixo nível, dados brutos | Ver todos os contadores de vm_statistics64 | Não |

## x free: a primeira escolha para a visão geral do sistema

JáFalamos em detalhe sobre isso; os recursos incluem:
- Arquitetura de duas camadas (Detail + vm_stat) que ajuda a entender a alocação de memória
- Codificação por cor para identificar na hora a memória recuperável e a não recuperável
- Ideal como o **primeiro passo** da análise

```bash
# Conferir rápido
x free

# Saída CSV para scripts
x free --csv

# Monitorização contínuo
x free -s 2
```

## x btop: powerhouse da análise no nível dos processos

O `x btop` é o monitor de recursos mais completo, especialmente útil para **identificar qual processo específico está a consumir memória**.

### Início rápido (visão focada em processos)

```bash
x btop -p 1
```

O parâmetro `-p 1` abre direto na visão focada em processos, mostrando:
- RSS (Resident Set Size) de cada processo
- VMS (Virtual Memory Size) de cada processo
- Gráficos de tendência de memória em tempo real

### Operações principais

| Atalho | Função | Cenário de análise de memória |
|----------|----------|--------------------------|
| `m` | Ordenar por memória | Achar rápido os vilões de memória |
| `/` | Filtro de pesquisa | Digita 'chrome' para ver os processos do Chrome |
| `p` | Próximo preset | Trocar o layout da visão |
| `Shift+p` | Preset anterior | Trocar o layout da visão |
| `?` | Painel de ajuda | Ver todos os atalhos |
| `q` | Sair | |

### 4 visões prontas

```bash
x btop -p 0  # Predefinição: exibição equilibrada de todos os recursos
x btop -p 1  # Focada em processos: maior área para a lista de processos (recomendada para análise de memória)
x btop -p 2  # Focada em CPU: maior área para os gráficos de CPU
x btop -p 3  # Focada em rede: maior área para o tráfego de rede
```

## x btm: estatísticas agrupadas da árvore de processos

O `x btm` é parecido com o `x btop`, mas oferece uma **visão em árvore de processos**, ideal para analisar **relações entre processos pai e filho**.

### Recurso principal: modo árvore

Pressiona `t` para alternar o Tree Mode, que exibe os processos na hierarquia pai-filho:

```
chrome (parent)
├── chrome Helper (GPU)      234 MiB
├── chrome Helper (Renderer) 189 MiB
├── chrome Helper (Renderer) 156 MiB
├── chrome Helper (Plugin)    89 MiB
└── ...
```

**Valor**: tu vês o **consumo total de memória do Chrome**, incluindo todos os processos filhos, em vez de processos individuais espalhados.

### Casos de uso

- Analisar o consumo total de memória de um navegador (Chrome/Safari)
- Analisar o consumo total de memória de uma IDE (VS Code) e dos seus processos de plugin
- Analisar a memória do grupo de processos de uma arquitetura de microsserviços

## x ps: consulta rápida e leve

Quando tu não queres abrir uma interface interativa e só queres uma **olhada rápida pela linha de comandos** na memória dos processos:

```bash
# Exibir os 10 processos mais críticos ordenados por memória
x ps -m | head -10

# Ver um processo específico
x ps -p chrome

# Formato conciso
x ps --no-header -o pid,comm,rss
```

**Recursos**:
- Início instantâneo (sem inicialização de UI)
- Adequado para usar em scripts
- Combina com o `watch` para uma monitorização simples: `watch -n 2 'x ps -m | head -5'`

## m mem: especialista em dados de baixo nível

O `m mem` exibe todos os campos da estrutura **vm_statistics64**, os dados brutos de mais baixo nível.

```bash
m mem
```

Exemplo de saída:
```
Size Per Page                 :       16384 (       16.000 KB )
Pages free                    :      131234 (        2.001 GB )
Pages active                  :      599703 (        9.145 GB )
Pages inactive                :      595135 (        9.078 GB )
Pages speculative             :         254 (        3.969 MB )
...
```

**Casos de uso**:
- Referência de dados brutos ao depurar problemas de memória
- Verificar a lógica de cálculo do `x free`
- Obter estatísticas precisas no nível de página

**Observação**: a saída são números brutos, exigindo interpretação e cálculo manual.

## Fluxo de trabalho combinando as ferramentas

### Cenário 1: descobrir falta de memória

```bash
# 1. Confere primeiro a visão geral do sistema (confirma que a memória está realmente apertada)
x free

# 2. Encontra os processos que consomem mais memória
x btop -p 1
# Pressiona 'm' para ordenar e ver quem está a consumir

# 3. Se for um app com vários processos, como um navegador, usa o btm para o consumo total
x btm
# Pressiona 't' para entrar no modo árvore
```

### Cenário 2: automação com scripts

```bash
# Obter o status de memória do sistema (formato CSV para scripts)
x free --csv --no-header

# Obter a memória dos processos (Top 5)
x ps -m | head -5
```

### Cenário 3: depuração profunda

```bash
# Ver várias fontes de dados ao mesmo tempo
x free &      # Terminal 1: visão geral
x btop -p 1   # Terminal 2: detalhes dos processos
m mem         # Terminal 3: referência de dados brutos
```

## Guia de seleção

| A tua necessidade | Ferramenta recomendada | Motivo |
|-----------|------------------|--------|
| Conferir rápido se a memória é suficiente | `x free` | A mais concisa, com alta densidade de informação |
| Descobrir qual processo usa memória | `x btop -p 1` | Ordenar por memória é o mais intuitivo |
| Ver a memória total do Chrome/VS Code | `x btm` | Estatísticas agrupadas do modo árvore |
| Extrair dados de memória em scripts | `x free --csv` / `x ps` | Sem interação, formato de saída estável |
| Depurar problemas de memória | `m mem` | Dados brutos do nível mais baixo |

## Resumo

O x-cmd oferece um **conjunto de ferramentas de análise de memória em camadas progressivas**:

1. **x free** - Responde "para onde foi a memória" no nível do sistema
2. **x btop/x btm** - Responde "quem está a usar memória" no nível dos processos
3. **x ps** - Consulta rápida e leve
4. **m mem** - Modo especialista em dados brutos

Escolhe a ferramenta certa para o teu cenário e localiza e resolve os problemas de memória com eficiência.
