---
url: /pt-pt/mod/claude/cookbook-4.md
---

# Tutorial de ligação do Claude Code ao modelo Kimi Code - assistente de programação com IA que entende melhor o chinês

## 🤔 Por que escolher o `x claude kimi`?

1.  **⚡ Configuração simplificada**: adeus à configuração tediosa, sem precisar ler a documentação do Claude Code para descobrir como alterar variáveis de ambiente ou a Base URL.
2.  **🤝 O melhor dos dois mundos**: mantém a excelente orquestração de tarefas e a capacidade de execução no terminal do Claude Code, aproveitando ao mesmo tempo o profundo conhecimento do Kimi sobre comentários em chinês e padrões de código localizados.
3.  **⚡ Configuração rápida**: todo o processo de adaptação leva menos de 5 segundos.

## 🚀 Início rápido

Tu não precisas configurar proxies complicados nem editar ficheiros `config` manualmente, basta seguir estes passos:

### 1️⃣ Configurar a API Key do Kimi Code

Depois de obter a [API Key do Kimi Code](https://www.kimi.com/code/console), tu não precisas de modificar ficheiros de configuração complicados manualmente. Basta usar o comando interativo do `x-cmd` para completar a inicialização do ambiente.

```bash
# Configurar a API key do Kimi Code
x kimi init
```

- **Configuração interativa**: o sistema vai pedir que tu digites a API Key que acabou de obter e define o modelo de IA a usar (como kimi-for-code).

- **Guardamento automático**: o x-cmd configura a key de forma segura nas variáveis de ambiente globais para as chamadas posteriores do `x claude` e dos módulos relacionados ao kimi.

### 2️⃣ Um comando abre um mundo novo

Digita direto no terminal:

```bash
x claude kimi
```

Depois que a configuração é concluída, ela faz todo o trabalho de adaptação por ti (incluindo a instalação de dependências e a configuração do ambiente) e abre diretamente a interface conhecida do Claude Code.

### 3️⃣ Começa a programar!

Agora tu podes dar comandos a ele como sempre:
*   "Ajude-me a analisar o gargalo de desempenho deste componente React."
*   "Com base na documentação de interface mais recente em chinês, ajude-me a escrever um módulo de chamada de API."
*   "Adiciona comentários detalhados em chinês a esta lógica."

Tu vais perceber que ele não só responde rápido como também entende com muita precisão os requisitos em chinês.

## ❓ Perguntas frequentes (FAQ)

### ❌ Q1: Usar o x claude kimi afeta a funcionalidade original do Claude Code?

Não. A essência do `x claude kimi` é substituir o motor de inferência subjacente (o backend do modelo). As poderosas capacidades de Agent do Claude Code (como ler ficheiros, executar comandos de teste, procurar código) continuam mantidas, ele apenas passa a seguir o agendamento de instruções do Kimi.

### 🔑 Q2: Preciso digitar a API Key toda vez que usar?

Não. O `x-cmd` gere a tua configuração com segurança. Depois que a configuração inicial é concluída, basta digitar `x claude kimi` para entrar diretamente no estado de trabalho.

### 💪 Q3: O modelo do Kimi é realmente forte o bastante para lidar com código?

O `x claude kimi` conecta-se ao modelo **kimi-for-code**, especialmente otimizado para cenários de código. Nos testes reais, ele tem uma forte capacidade de raciocínio lógico em contextos longos, especialmente ao lidar com bases de código legadas de grande porte. Combinado com a funcionalidade de pesquisa do Claude Code, os resultados frequentemente superam as expectativas.
