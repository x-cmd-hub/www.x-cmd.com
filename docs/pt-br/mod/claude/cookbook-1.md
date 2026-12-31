---
url: /pt-br/mod/claude/cookbook-1.md
---

# Guia de início rápido do Claude Code - Tutorial do x claude

Este guia vai ajudar você a entender em minutos os recursos comuns do x claude e a começar rapidamente com o Claude Code, experimentando as capacidades de um agente de programação com IA.

## 1. Zero barreira! Instalação e inicialização automáticas do Claude Code

**Você não precisa instalar o Claude Code manualmente**. Ao rodar o comando x claude, o x-cmd detecta automaticamente se o Claude Code já está instalado no ambiente atual.
Se ainda não estiver instalado, o x-cmd baixa, instala e configura para você, sem nenhuma operação manual ao longo do processo. Não é preciso implantar o Node.js manualmente nem cuidar da instalação de dependências.

## 2. Liberdade de modelo! Conecte Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM e outros modelos de IA

### Conectar os modelos oficiais do Claude

O Claude Code usa por padrão os modelos da série Claude da Anthropic (como Claude Sonnet 4.5, Claude Opus 4.1 etc.). Para usar esses modelos, é preciso fazer login na sua conta Claude.

- Formas de login: quando você roda o x claude pela primeira vez, o sistema pede o login automaticamente. Você pode escolher entre:
    * Conta Claude.ai (recomendado): indicada para assinantes individuais. Basta fazer login com a sua conta Claude.ai, sem nenhuma configuração adicional.
    * Conta do Claude Console: indicada para desenvolvedores e usuários corporativos. Faça login via API Key, com cobrança pelo uso real, o que oferece formas de pagamento mais flexíveis e cotas de uso mais altas.

![1](/pt-br/image/mod/claude.1_1.webp)

Depois que o login é concluído, suas credenciais são criptografadas e salvas localmente de forma automática. Não é preciso repetir o login nos usos seguintes, o sistema lê automaticamente as informações de credenciais salvas.

### Conectar o DeepSeek/Gemini e outros modelos

Além dos modelos da série Claude, o x claude também suporta conectar outros modelos de IA como backend do Claude Code.

Por exemplo, você pode trocar facilmente o Claude Code para usar o modelo DeepSeek:
```bash
x deepseek init
x claude ds
```

![2](/pt-br/image/mod/claude.1_2.webp)

Depois de executar os comandos acima, o Claude Code usará automaticamente o modelo DeepSeek para o diálogo e a assistência de programação. Da mesma forma, você também pode conectar o Gemini, o Kimi, o Zhipu e outros modelos conforme precisar.

Para métodos mais detalhados de conexão de modelos, consulte a documentação correspondente:
- [Conectar o modelo GLM](/pt-br/mod/claude/cookbook-2.md)
- [Conectar o modelo DeepSeek](/pt-br/mod/claude/cookbook-5.md)

## 3. Tecnologia de ponta do terminal! Chame o x-cmd no diálogo do Claude Code

O Claude Code tem capacidade de execução de comandos de terminal embutida. Você pode chamar diretamente comandos `x` para fazer operações de sistema ou scripts dentro do diálogo. As operações específicas são:

![3](/pt-br/image/mod/claude.1_3.webp)

1. Use a tecla `!` no diálogo do Claude Code para entrar no modo Bash (Bash mode).
2. Continue digitando o comando `x` que deseja executar (como o comando `x ip`) na caixa de diálogo. Depois de apertar Enter, o Claude Code executa o comando no ambiente do terminal e incorpora automaticamente a saída ao contexto do diálogo para análise, formatação ou processamento posteriores.

Você também pode fazer o Claude Code chamar a linha de comando proativamente para concluir tarefas mencionando o x-cmd no diálogo:

```bash
> Use x-cmd para obter e analisar as informações da interface de rede
```

O Claude Code gera comandos a partir das instruções, executa-os e devolve resultados estruturados.

## 4. Amplie as skills de IA! Gerencie as Claude Agent Skills com o x-cmd

O Claude Code suporta o mecanismo de Agent Skills, que permite que o seu Claude Code lide melhor com tarefas complexas específicas por meio de skills estendidas, como escrever documentos técnicos seguindo diretrizes de marca, fazer análises avançadas de dados ou revisar código segundo as melhores práticas. Você pode gerenciar essas skills pelo comando `skill` do módulo `x claude`. Aqui vão alguns exemplos de uso comuns:

1. Consultar as skills profissionais disponíveis: você pode usar o comando `x claude skill ll` para consultar a lista de Agent Skills compartilhadas pela **plataforma x-cmd e pela comunidade**.
2. Adicionar skills profissionais ao Claude Code: depois de definir quais skills você precisa, use o comando `x claude skill use` para instalar rapidamente a partir de repositórios remotos ou caminhos locais.

![4](/pt-br/image/mod/claude.1_4.webp)

> Importante: depois que a instalação for concluída, certifique-se de reiniciar o Claude Code para garantir que as novas Agent Skills sejam carregadas e ativadas corretamente.

Para mais conteúdo sobre `x claude skill`, consulte o artigo a seguir:
- [x claude skill - Gerenciamento de skills profissionais para agentes de IA](/pt-br/mod/claude.md)
