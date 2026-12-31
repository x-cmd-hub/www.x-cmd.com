---
url: /pt-br/mod/hotkey/cookbook-1.md
---

# Não sabe escrever comandos? Aperte Ctrl+X e deixe a IA ajudar

Você já se encontrou nestas situações ao digitar comandos no terminal:

- Os argumentos do comando são complexos demais para lembrar?
- Um erro de digitação gerou páginas de erros e você não sabe o que está errado?
- Passou meia hora procurando no Google e ainda não tem certeza da sintaxe correta?

**Aperte Ctrl+X e deixe a IA ajudar!** Este é o recurso de assistente de IA do terminal trazido pelo x-cmd. Basta apertar uma tecla de atalho, descrever o que você precisa, e a IA devolve o comando correto.

## Início rápido

```bash
# Configurar o assistente de IA
x hotkey co init

# Associar o assistente de IA ao atalho Ctrl+X
x hotkey use co
```

Depois de habilitado, **aperte Ctrl+X sempre que encontrar um erro de comando ou não souber como escrever um**.

## Casos de uso

### Cenário 1: você não sabe escrever um comando

Quer apagar arquivos modificados há três dias, mas não lembra dos parâmetros do comando `find`. Aperte **Ctrl+X** para chamar o assistente de IA e digite o seu pedido:

```
🤖: Quero apagar arquivos modificados há três dias
```

A IA entrega na hora o comando correto:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### Cenário 2: você não entende as mensagens de erro

Você roda um comando `docker` e recebe páginas de erros em inglês, se sentindo sobrecarregado:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

Aperte **Ctrl+X** para chamar a IA e cole a mensagem de erro:

```
🤖: O que significa este erro? Como eu corrijo?
```

A IA analisa a causa na hora e dá uma solução:

```
A porta 80 está ocupada. Pare o processo que está usando-a, ou use outra porta:
docker run -p 8080:80 nginx
```

**Chega de copiar mensagens de erro para pesquisar no Google!**

### Cenário 3: comandos que diferem entre plataformas

Você usa macOS no trabalho e um servidor Linux em casa — alguns parâmetros de comando são diferentes:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

Aperte **Ctrl+X** para chamar a IA e descreva o seu problema:

```
🤖: Por que este comando não funciona no macOS?
```

A IA sabe que você está no macOS e dá uma alternativa compatível:

```
O macOS não tem o pigz. Use o gzip que já vem embutido:
tar -czvf archive.tar.gz folder/
```

## Comparação com a busca no navegador

| Situação | Busca no navegador | Aperte Ctrl+X |
|----------|---------------|--------------|
| Consultar a sintaxe de um comando | Pesquisar "linux apagar arquivos modificados há 3 dias", rolar n resultados e comparar qual é o certo | Descrever a sua necessidade, a IA devolve a resposta direto |
| Corrigir erros | Copiar o erro → colar na busca → achar um blog → comparar soluções | Colar o erro na IA → solução na hora |
| Conferir o uso de parâmetros | Pesquisar "parâmetros do comando tar" → ler man pages longas | Perguntar à IA → explicação simples |

**Ganhos de eficiência:**

- Sem trocar de janela (navegador ↔ terminal)
- Sem anúncios ou spam para rolar
- A IA conhece o seu sistema e dá respostas mais precisas

## Perguntas frequentes (FAQ)

### Q: Aperto Ctrl+X e nada acontece?

- Primeiro rode `x hotkey use co` para habilitar o recurso
- O Bash 3.x exige apertar Ctrl+X duas vezes; no Bash 4.x/Zsh basta uma
- Certifique-se de estar usando Bash ou Zsh

### Q: Preciso configurar uma API key?

Sim. No primeiro uso, você será guiado para configurar a API key de um provider de IA (OpenAI, Claude etc.).

### Q: Quais providers de IA são suportados?

Suporta os principais serviços de IA: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen e mais.
