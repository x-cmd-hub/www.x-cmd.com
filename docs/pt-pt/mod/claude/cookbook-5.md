---
url: /pt-pt/mod/claude/cookbook-5.md
---

# Ativa o modo Max e o contexto de 1M do DeepSeek-V4-Pro e liberta todo o poder do modelo de bandeira da China

O DeepSeek-V4-Pro é hoje o melhor modelo de programação da China:

- **Desempenho de código de ponta**: Codeforces 3206 (superando o GPT-5.4), LiveCodeBench 93.5, SWE Verified 80.6%
- **Contexto de um milhão de tokens**: janela de contexto de 1M, que lida com bases de código grandes sem esforço
- **Modo de raciocínio Max**: um raciocínio bem mais profundo quando ativado, otimizado para tarefas de programação complexas

O `x claude ds` já vem com o modo Max e o contexto de 1M configurados por defeito — sem nenhum ajuste manual.

## Início rápido

### Passo 1: Configurar a API Key do DeepSeek

Depois de obter uma API Key na [Plataforma DeepSeek](https://platform.deepseek.com/api_keys), configura-a com um único comando:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### Passo 2: Iniciar o Claude Code

```bash
x claude ds
```

É só isso.

## Perguntas frequentes (FAQ)

### Q: O que o `x claude ds` configura automaticamente?

O `x claude ds` resolve três coisas por baixo dos panos:

| Configuração | Valor definido automaticamente | Finalidade |
|--------|-----------|------|
| Modelo | `deepseek-v4-pro[1m]` | Ativa a janela de contexto de um milhão de tokens |
| Modo de raciocínio | `max` | Habilita a capacidade de raciocínio mais forte |
| Modelo do subagente | `deepseek-v4-flash` | Troca automaticamente para o modelo leve em tarefas simples, equilibrando velocidade e custo |

O modo `max` aumenta muito a profundidade do raciocínio, permitindo que o modelo pense de forma mais criteriosa antes de responder. A melhora é especialmente perceptível em algoritmos complexos, refatorações de múltiplos ficheiros e correções de bugs não triviais.

### Q: Por que DeepSeek-V4-Pro + modo Max é a melhor escolha para programação?

O preço da API do DeepSeek-V4-Pro é apenas 1/5 a 1/10 dos modelos internacionais mais usados. Para desenvolvedores que usam programação assistida por IA com frequência, o uso a longo prazo pode economizar mais de 80% em custos.

### Q: Como defino o DeepSeek-V4-Pro como modelo predefinido do Claude Code?

Executa o comando a seguir para gravar a configuração do DeepSeek do `x claude ds` em `~/.claude/settings.json`. Depois disso, todo comando `claude` usará automaticamente o DeepSeek:

```bash
x claude use ds
```

### Q: Preciso ativar manualmente o modo Max ou o contexto de 1M?

Não. O `x claude ds` usa o modelo `deepseek-v4-pro[1m]` com o esforço de raciocínio definido como `max` por defeito — nenhuma configuração é necessária.

### Q: Qual a diferença entre V4-Flash e V4-Pro?

| | V4-Pro | V4-Flash |
|---|---|---|
| Posicionamento | Bandeira, capacidade de código mais forte | Leve, custo-benefício extremo |
| Parâmetros totais | 1.6T | 284B |
| Parâmetros ativos | 49B | 13B |
| Melhor para | Arquitetura complexa, grandes refatorações | Completamentos do dia a dia, perguntas simples |

O `x claude ds` usa o V4-Pro como modelo principal e o V4-Flash como modelo do subagente, equilibrando desempenho e custo.
