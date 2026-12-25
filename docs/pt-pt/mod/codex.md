---
url: /pt-pt/mod/codex.md
---
# x codex

O codex é um assistente de programação com IA baseado no terminal, desenvolvido pela OpenAI.

Liga-se à API da OpenAI para compreender a tua base de código local, executar comandos shell, gerar patches e ajudar-te em tarefas de desenvolvimento através de prompts conversacionais.

Com suporte a execução segura, estratégias de aprovação e compreensão contextual do código, o codex melhora a experiência do programador, levando assistência de IA poderosa diretamente ao teu terminal.

Projeto: https://github.com/openai/codex

## Exemplos

Iniciar o modo de conversa interativo

```sh
x codex
```

Gerar código usando um prompt em linguagem natural

```sh
x codex e "用 Rust 实现冒泡排序"
```

Executar um comando descrito em linguagem natural

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Iniciar sessão no Codex com uma chave de API especificada

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Executar o Codex com um modelo específico

```sh
x codex --model gpt-4.1
```

Executar os comandos gerados numa sandbox só de leitura

```sh
x codex --sandbox read-only
```

Ativar o modo totalmente automático (pedir aprovação apenas em caso de falha)

```sh
x codex --full-auto
```

Ativar a pesquisa na web e consultar as bibliotecas assíncronas mais recentes do Rust

```sh
x codex --search "最新的 Rust async 库"
```

Injetar o mecanismo de skills no ambiente Codex ao nível do utilizador

```sh
x codex skill
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x codex deepseek](/pt-pt/mod/codex/deepseek.md) | Iniciar o codex e ligar ao modelo DeepSeek. |
| [x codex kimi](/pt-pt/mod/codex/kimi.md) | Iniciar o codex e ligar ao modelo kimi k2. |
| [x codex zhipu](/pt-pt/mod/codex/zhipu.md) | Iniciar o codex e ligar ao modelo zhipu. |
| [x codex minimax](/pt-pt/mod/codex/minimax.md) | Iniciar o codex e ligar ao modelo MiniMax. |
| [x codex doubao](/pt-pt/mod/codex/doubao.md) | Iniciar o codex e ligar ao modelo doubao. |
| [x codex skill](/pt-pt/mod/codex/skill.md) | Gerir o mecanismo de skills no Codex ao nível do utilizador |
