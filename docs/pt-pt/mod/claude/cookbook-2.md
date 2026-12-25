---
url: /pt-pt/mod/claude/cookbook-2.md
---

# Tutorial de ligação do Claude Code ao modelo Zhipu GLM-5 - Guia de configuração do x claude zhipu

## 🤔 Por que escolher o `x claude zhipu`?

1.  **⚡ Configuração simplificada**: adeus à configuração tediosa, sem precisar ler a documentação do Claude Code para descobrir como alterar variáveis de ambiente ou a Base URL.
2.  **🤝 O melhor dos dois mundos**: mantém a excelente orquestração de tarefas e a capacidade de execução no terminal do Claude Code, aproveitando ao mesmo tempo os padrões profissionais da Zhipu AI em geração de código e correção de bugs.
3.  **⚡ Configuração rápida**: todo o processo de adaptação leva menos de 5 segundos.

## 🚀 Início rápido

Tu não precisas configurar proxies complicados nem editar ficheiros `config` manualmente, basta seguir estes passos:

### 1️⃣ Configurar a API Key da Zhipu AI

Depois de obter a [API Key da Zhipu AI](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys), tu não precisas de modificar ficheiros de configuração complicados manualmente. Basta usar o comando interativo do `x-cmd` para completar a inicialização do ambiente.

```bash
# Configurar a API key da zhipu
x zhipu init
```

- **Configuração interativa**: o sistema vai pedir que tu digites a API Key que acabou de obter e define o modelo de IA a usar (como glm-5).

- **Guardamento automático**: o x-cmd configura a key de forma segura nas variáveis de ambiente globais para as chamadas posteriores do `x claude` e dos módulos relacionados à zhipu.

### 2️⃣ Um comando abre um mundo novo

Digita direto no terminal:

```bash
x claude zhipu
```

Depois que a configuração é concluída, ela faz todo o trabalho de adaptação por ti (incluindo a instalação de dependências e a configuração do ambiente) e abre diretamente a interface conhecida do Claude Code.

### 3️⃣ Começa a programar!

Agora tu podes dar comandos a ele como sempre:
*   "Ajude-me a refatorar esta função Python para melhorar a legibilidade do código."
*   "Analisa a complexidade de tempo deste código JavaScript."
*   "Gere a estrutura correspondente de tabelas de base de dados com base neste documento de requisitos."

Tu vais perceber que ele não só tem uma forte capacidade de compreensão como também pensa de forma clara ao lidar com lógica complexa, com alta qualidade de código.

## ❓ Perguntas frequentes (FAQ)

### ❌ Q1: Usar o x claude zhipu afeta a funcionalidade original do Claude Code?

Não. A essência do `x claude zhipu` é substituir o motor de inferência subjacente (o backend do modelo). As poderosas capacidades de Agent do Claude Code (como ler ficheiros, executar comandos de teste, procurar código) continuam mantidas, ele apenas passa a seguir o agendamento de instruções da Zhipu AI.

### 🔑 Q2: Preciso digitar a API Key toda vez que usar?

Não. O `x-cmd` gere a tua configuração com segurança. Depois que a configuração inicial é concluída, basta digitar `x claude zhipu` para entrar diretamente no estado de trabalho.

### 💪 Q3: O modelo da Zhipu AI é realmente forte o bastante para lidar com código?

O `x claude zhipu` conecta-se ao **modelo GLM-5 recém-lançado** da Zhipu AI, que foi amplamente otimizado para compreensão, geração e depuração de código.
