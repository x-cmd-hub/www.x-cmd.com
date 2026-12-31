---
url: /pt-br/mod/claude/cookbook-9.md
---

# Configuração automática de servidores MCP e pacotes de skills no Claude Code - guia completo do x claude create

## ✨ Principais recursos: ambiente pronto de uma só vez

O `x claude cr` configura automaticamente os seguintes componentes principais:

- 🔌 **Servidores MCP**: instala e configura automaticamente os servidores Model Context Protocol mais úteis.
- 🎯 **Sistema de pacotes de skills**: pré-instala pacotes de skills práticos, como design de frontend e criação de skills, para ampliar as capacidades profissionais do Claude.
- 🛠️ **Toolchain de desenvolvimento**: integra o Chrome DevTools, ferramentas de análise de código etc., para montar um ecossistema de desenvolvimento completo.

## 🚀 Início rápido

### 1️⃣ Ambiente básico: pronto com um clique

Rode o comando a seguir na raiz do projeto para montar rapidamente um ambiente de desenvolvimento padrão:

```bash
x claude cr
```

Isso configura automaticamente:
- 🐙 **GitHub MCP**: lê diretamente o código de repositórios do GitHub, cria PRs e gerencia Issues dentro das conversas.
- 🧠 **Memory MCP**: dá ao Claude memória de longo prazo para ele lembrar das especificações e preferências do seu projeto.
- 💭 **Sequential-thinking MCP**: ativa o modo "deep thinking", deixando os passos da IA mais rigorosos ao lidar com lógica complexa.
- 📁 **Filesystem MCP**: oferece operações de arquivos locais mais seguras e em conformidade.
- 🎨 **Pacotes de skills**: pré-instala ferramentas de design de frontend e de criação de skills para deixar a IA mais ciente do negócio.

### 2️⃣ Modo avançado: customize como precisar

Se você é um desenvolvedor full-stack ou precisa de toolchains específicos, também há configurações mais flexíveis:

*   **Quer capacidades de controle do navegador?** (web scraping, testes de UI)
    ```bash
    x claude cr --chrome
    ```
*   **Precisa de análise profunda de código?** (use o motor Serena para sugestões de refatoração)
    ```bash
    x claude cr --serena
    ```
*   **Quer mesmo tudo?** (instale todas as ferramentas disponíveis e monte a configuração completa)
    ```bash
    x claude cr --all
    ```

## ❓ Perguntas frequentes (FAQ)

### Q1: Se eu já configurei o Claude Code, rodar isto vai sobrescrever minha configuração?

**Pode ficar tranquilo, não vai.** O `x claude cr` usa uma estratégia de configuração incremental. Ele detecta de forma inteligente os servidores MCP e as ferramentas já existentes, **instalando apenas o que está faltando**. Suas configurações personalizadas originais são preservadas.

### Q2: O que devo fazer se der erro durante a instalação?

Normalmente é porque dependências básicas (como `npm` ou `python`) estão faltando. O `x claude cr` tenta um reparo automático, mas, se falhar, verifique sua conexão de rede ou as permissões. Você também pode diagnosticar os problemas com `x claude doctor` (se esse recurso existir) ou consultando os logs.

### Q3: Como removo essas configurações?

O `x claude cr` foca em "instalação". Se quiser remover um servidor MCP, use o comando de gerenciamento de MCP do Claude Code:

```bash
x claude mcp remove <server-name>
```

Ou edite manualmente os arquivos de configuração para fazer a limpeza.

### Q4: O que é o Sequential-thinking? Para que serve?

É uma ferramenta MCP poderosa. Ela obriga o Claude a fazer um raciocínio lógico estruturado em um bloco oculto antes de gerar o código. **Em tarefas de refatoração complexas ou problemas de algoritmo, ativar esse recurso reduz significativamente as alucinações da IA e melhora a precisão do código.**
