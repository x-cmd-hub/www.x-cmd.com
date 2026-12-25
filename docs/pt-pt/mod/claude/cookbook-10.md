---
url: /pt-pt/mod/claude/cookbook-10.md
---

# Tutorial: como conectar o Claude Code à GPU nacional da Moore Threads - guia de configuração do x claude mthreads

## 🤔 Por que escolher o `x claude mthreads`?

1.  **🇨🇳 Nacional, independente e sob o teu controlo**: a GPU nacional MTT S5000 oferece capacidade de computação em precisão total, com otimização profunda da colaboração entre software e hardware — sem se preocupar mais com "gargalos" de poder computacional.
2.  **⚡ Melhor custo-benefício**: teste gratuito de 30 dias por tempo limitado, com limite de 100 desenvolvedores por dia; depois disso, o preço dos pacotes é apenas 1/3 do Claude Pro, com uso superior a 3 vezes.
3.  **🧠 Modelo de programação**: o modelo GLM-4.7 está no primeiro nível do ranking do Code Arena, otimizado especificamente para cenários de código.
4.  **🔧 Acesso sem barreiras**: tchau configuração tediosa — não é preciso estudar variáveis de ambiente nem Base URL, a adaptação completa leva 10 segundos.

## 🚀 Início rápido

Tu não precisas configurar proxies complicados nem editar ficheiros `config` manualmente, basta seguir estes passos:

### 1️⃣ Configurar a API Key da Moore Threads

Depois de obter a [API Key da Moore Threads](https://code.mthreads.com/), tu não precisas de modificar manualmente ficheiros de configuração complicados. Basta usar o comando interativo do `x-cmd` para inicializar o ambiente.

```bash
# Configurar a API key do mthreads
x mthreads init
```

- **Configuração interativa**: o sistema vai pedir a API Key que tu acabaste de obter e deixar-te definir o modelo de IA a usar (como glm-4.7).

- **Guardamento automático**: o x-cmd configura a key com segurança em variáveis de ambiente globais, para as chamadas seguintes do `x claude` e dos módulos relacionados ao mthreads.

### 2️⃣ Um comando abre um mundo novo

Digita direto no terminal:

```bash
x claude mt
```

Com a configuração concluída, ele faz todo o trabalho de adaptação por ti (incluindo a instalação de dependências e a configuração do ambiente) e abre direto a interface conhecida do Claude Code.

### 3️⃣ Começa a programar!

Agora tu podes passar ordens como sempre:
*   "Ajude a refatorar este projeto Python e otimizar os gargalos de desempenho."
*   "Com base na documentação técnica chinesa mais recente, ajude a escrever um módulo."
*   "Analisa possíveis problemas neste código e explique em chinês."

Tu vais perceber que ele não só responde rápido, mas que a capacidade de compreensão do GLM-4.7 em cenários de programação em chinês é muito precisa.

## ❓ Perguntas frequentes (FAQ)

### ❌ Q1: Usar o x claude mt afeta as funcionalidades originais do Claude Code?

Não. A essência do `x claude mt` é substituir o motor de inferência (Model Backend) subjacente. As poderosas capacidades de Agent do Claude Code (como ler ficheiros, executar comandos de teste e procurar código) continuam intactas; ele agora apenas segue o agendamento de instruções do modelo GLM-4.7.

### 🔑 Q2: Preciso digitar a API Key toda vez que usar?

Não. O `x-cmd` gere a tua configuração com segurança. Depois da primeira configuração, basta digitar `x claude mt` para entrar direto no estado de trabalho.

### 💪 Q3: A capacidade de programação do GLM-4.7 é realmente forte o suficiente?

O GLM-4.7 é um modelo de programação de alta eficiência, profundamente otimizado pela Moore Threads em parceria com a Silicon Flow, e está no primeiro nível do ranking do Code Arena. Nos testes realizados, ele mostra forte capacidade de raciocínio lógico em contextos longos. Combinado com o poder computacional em precisão total da MTT S5000, tanto a velocidade de resposta quanto a qualidade do código ficam garantidas.

### 🌐 Q4: Qual a diferença para outros adaptadores de modelos nacionais (como o x claude kimi)?

Os dois oferecem uma ótima experiência com modelos nacionais, mas com ênfases um pouco diferentes:
- **x claude kimi**: o modelo Kimi Code tem mais vantagens em contexto ultralongo (2 milhões de palavras) e na compreensão de documentos em chinês, adequado para lidar com bases de código legadas de grande porte.
- **x claude mt**: com base no poder computacional da GPU nacional MTT S5000, o GLM-4.7 se destaca na velocidade de geração de código, com preços mais competitivos, indicado para quem procura custo-benefício e alternativas nacionais.
