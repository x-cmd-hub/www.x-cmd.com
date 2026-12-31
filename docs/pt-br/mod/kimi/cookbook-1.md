---
url: /pt-br/mod/kimi/cookbook-1.md
---

# Mais rápido que o Claude Code, o assistente de programação doméstico Kimi Code

Usa o Claude Code ou o Cursor com conexão instável e timeouts frequentes?

Hoje, aqui vai uma opção melhor, acessível direto na China, com melhor compreensão do chinês e operação superior no terminal — **Kimi CLI**.

## O que é o Kimi CLI?

O Kimi CLI é um agente de programação com IA no terminal lançado pela Moonshot AI.

| Recurso | Claude Code | Cursor | Kimi CLI |
|---------|-------------|--------|----------|
| Rede | Exige VPN | Exige VPN | **Acessível na China** |
| Chinês | Média | Média | **Melhor** |
| Terminal | Limitado | Nenhum | **Controle total** |

## Instalação

Um comando:

```sh
x kimi
```

Ele se autoinstala na primeira execução. Para atualizar:

```sh
x kimi --upgrade
```

## Principais vantagens

### 1. Acessível na China, sem precisar de VPN

Tanto o Claude Code quanto o Cursor exigem uma conexão de VPN estável. O Kimi CLI funciona direto na China, com respostas mais rápidas e estáveis.

### 2. Melhor compreensão do chinês

Como uma IA doméstica, o Kimi entende instruções em chinês com mais precisão:

```
帮我写一个批量重命名图片的脚本，按拍摄日期重命名
```

O exemplo foi propositalmente escrito em chinês. Contexto como "data de captura" é melhor entendido pelo Kimi do que pelo Claude.

### 3. Nativo de terminal de verdade

Pressione `Ctrl-X` para alternar para o modo de comandos do shell, e a IA executa qualquer comando de terminal para você:

```
帮我创建一个 React 项目并启动开发服务器
```

Este exemplo também é propositalmente um pedido em chinês. O Kimi executa em sequência `npx create-react-app`, `npm install`, `npm start` — tudo de uma vez.

### 4. Suporte ao protocolo ACP

Suporte nativo ao Agent Client Protocol, integrado de forma suave ao Zed, ao JetBrains e a outros editores:

```json
{
  "agent_servers": {
    "Kimi Code CLI": {
      "command": "kimi",
      "args": ["acp"],
      "env": {}
    }
  }
}
```

## Experiência comparada

### Cenário: corrigir erros

**Cursor**: abrir o editor → esperar a indexação → clicar com o botão direito em AI Chat → colar o erro → 30s+

**Kimi CLI**: "olha esse erro para mim: TypeError: Cannot read property 'map' of undefined", resultado em 3 segundos.

### Cenário: escrever scripts

O Kimi entende melhor as instruções em chinês e dá conta de requisitos mais complexos.

## Quando usar o Kimi CLI

- Conexão instável, respostas lentas
- Muitas necessidades de compreensão de instruções em chinês
- Cenários de operação puramente no terminal
- Quer uma velocidade de resposta maior

## Resumo

- Instalar: `x kimi`
- Atualizar: `x kimi --upgrade`
- Site: https://github.com/MoonshotAI/kimi-cli

Achou útil? Curta e compartilhe～
