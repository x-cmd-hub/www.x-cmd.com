---
url: /pt-pt/mod/claude/cookbook-9.md
---

# Configuração automática de servidores MCP e pacotes de skills no Claude Code - guia completo do x claude create

## ✨ Principais recursos: ambiente pronto de uma só vez

O `x claude cr` configura automaticamente os seguintes componentes principais:

- 🔌 **Servidores MCP**: instala e configura automaticamente os servidores Model Context Protocol mais úteis.
- 🎯 **Sistema de pacotes de skills**: pré-instala pacotes de skills práticos, como design de frontend e criação de skills, para ampliar as capacidades profissionais do Claude.
- 🛠️ **Toolchain de desenvolvimento**: integra o Chrome DevTools, ferramentas de análise de código etc., para montar um ecossistema de desenvolvimento completo.

## 🚀 Início rápido

### 1️⃣ Ambiente básico: pronto com um clique

Executa o comando a seguir na raiz do projeto para montar rapidamente um ambiente de desenvolvimento predefinido:

```bash
x claude cr
```

Isso configura automaticamente:
- 🐙 **GitHub MCP**: lê diretamente o código de repositórios do GitHub, cria PRs e gere Issues dentro das conversas.
- 🧠 **Memory MCP**: dá ao Claude memória de longo prazo para ele lembrar das especificações e preferências do teu projeto.
- 💭 **Sequential-thinking MCP**: ativa o modo "deep thinking", deixando os passos da IA mais rigorosos ao lidar com lógica complexa.
- 📁 **Filesystem MCP**: oferece operações de ficheiros locais mais seguras e em conformidade.
- 🎨 **Pacotes de skills**: pré-instala ferramentas de design de frontend e de criação de skills para deixar a IA mais ciente do negócio.

### 2️⃣ Modo avançado: customize como precisar

Se tu és um desenvolvedor full-stack ou precisas de toolchains específicos, também há configurações mais flexíveis:

*   **Queres capacidades de controlo do navegador?** (web scraping, testes de UI)
    ```bash
    x claude cr --chrome
    ```
*   **Precisas de análise profunda de código?** (usa o motor Serena para sugestões de refatoração)
    ```bash
    x claude cr --serena
    ```
*   **Queres mesmo tudo?** (instala todas as ferramentas disponíveis e monta a configuração completa)
    ```bash
    x claude cr --all
    ```

## ❓ Perguntas frequentes (FAQ)

### Q1: Se eu já configurei o Claude Code, executar isto vai sobrescrever minha configuração?

**Pode ficar tranquilo, não vai.** O `x claude cr` usa uma estratégia de configuração incremental. Ele deteta de forma inteligente os servidores MCP e as ferramentas já existentes, **instalando apenas o que está a faltar**. As tuas configurações personalizadas originais são preservadas.

### Q2: O que devo fazer se der erro durante a instalação?

Normalmente é porque dependências básicas (como `npm` ou `python`) estão a faltar. O `x claude cr` tenta um reparo automático, mas, se falhar, verifica a tua ligação de rede ou as permissões. Tu também podes diagnosticar os problemas com `x claude doctor` (se esse recurso existir) ou consultando os logs.

### Q3: Como removo essas configurações?

O `x claude cr` foca em "instalação". Se quiseres remover um servidor MCP, usa o comando de gestão de MCP do Claude Code:

```bash
x claude mcp remove <server-name>
```

Ou edita manualmente os ficheiros de configuração para fazer a limpeza.

### Q4: O que é o Sequential-thinking? Para que serve?

É uma ferramenta MCP poderosa. Ela obriga o Claude a fazer um raciocínio lógico estruturado num bloco oculto antes de gerar o código. **Em tarefas de refatoração complexas ou problemas de algoritmo, ativar esse recurso reduz significativamente as alucinações da IA e melhora a precisão do código.**
