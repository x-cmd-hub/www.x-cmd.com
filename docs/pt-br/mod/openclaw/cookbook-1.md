---
url: /pt-br/mod/openclaw/cookbook-1.md
---

# Instalação rápida do openclaw

::: danger
⚠️ Aviso de segurança
OpenClaw (anteriormente conhecido como Clawdbot) e seus recursos relacionados a agentes podem trazer certos riscos. Para evitar que um agente saia do controle ou fique rodando continuamente, o X-CMD fornece uma ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta serve como um "freio de emergência" e pode realizar as seguintes ações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados
- Preservação de dados: arquiva os dados de memória do agente
- Limpeza completa: apaga o diretório de execução original para eliminar o risco de recuperação automática

Leitura relacionada: [[0201] Não use clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

## Prévia rápida

```bash
# Se você ainda não instalou o x-cmd, rode este comando
eval "$(curl https://get.x-cmd.com)"

# Se você está no macOS mas não tem o brew, instale o brew primeiro
x install brew

# Instalar o openclaw e as versões mais recentes dos comandos e ambientes exigidos pelas skills comuns
x openclaw --install
```

## Explicação detalhada

### Se você ainda não instalou o x-cmd, basta abrir o terminal:

O x-cmd é um kit de ferramentas de linha de comando com recursos poderosos tanto para usuários humanos quanto para IA. Ele também simplifica os métodos de instalação de muitas ferramentas.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
Se você ainda não sabe como instalar, consulte https://x-cmd.com/start
:::

Observe que você pode precisar de uma versão mais nova do x-cmd para ter o módulo openclaw, rode:

```bash
x upgrade beta
```

### Instalar o clawdbot/openclaw

Para usar melhor o clawdbot/openclaw, criamos o módulo openclaw. Os usuários podem instalá-lo e usá-lo com um clique:

```bash
x openclaw --install
```

![openclaw-install](/pt-br/image/mod/openclaw.1_1.webp)

::: warning
Este comando instala não só o openclaw, mas também as ferramentas de linha de comando comuns necessárias para rodar o openclaw, como ferramentas de comunicação etc. Além disso, se você estiver no macOS, ele vai chamar o brew para instalar as ferramentas específicas do macOS
:::

Se você não tem o brew, pode rodar `x i brew` para instalar o brew rapidamente:

![install-brew](/pt-br/image/mod/openclaw.1_2.webp)

## Próximo passo -- Configuração

::: info
Não se preocupe, isso também é simples, só exige mais paciência
:::
